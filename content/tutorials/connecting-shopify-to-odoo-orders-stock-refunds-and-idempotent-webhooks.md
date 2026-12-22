---
title: "Connecting Shopify to Odoo: orders, stock, refunds and idempotent webhooks"
description: How I connect a Shopify storefront to Odoo without duplicate orders or stock drift: verified webhooks, a PostgreSQL queue, SKU mapping, one-way inventory sync, clean refund handling and a nightly reconciliation job.
date: 2026-12-22
type: tutorial
tags: [shopify, odoo, erp, ecommerce, webhooks, python, automation]
---

# Connecting Shopify to Odoo: orders, stock, refunds and idempotent webhooks

A reliable Shopify-to-Odoo integration is not a pair of direct API calls. It is a small middleware service with a queue between the storefront and the ERP: Shopify sends signed webhooks, your receiver verifies the HMAC and stores the event with an idempotency key, a worker creates or updates the Odoo record through a dedicated integration user, and a scheduled reconciliation job catches anything a webhook missed.

I have built and maintained e-commerce and ERP integrations alongside the 15+ AI systems I run for a manufacturing group in the UAE. Most integration failures I see come from the same four mistakes: trusting webhooks to arrive once and in order, syncing stock both ways without a clear source of truth, forgetting partial refunds and cancellations, and letting an off-the-shelf connector write directly with an administrator key. The code below is generic Python showing the pattern I actually use.

## Step 1: decide the source of truth before writing code

Every field in the integration needs one owner. If both Shopify and Odoo think they own stock levels or product prices, they will overwrite each other during a busy hour and nobody will trust either screen.

The split that holds up cleanly in practice:

- **Odoo owns** inventory on hand, SKU master data, cost prices, accounting entries and fulfilment status.
- **Shopify owns** storefront presentation, checkout, payment capture, customer-facing discounts and shipping labels if those are bought at checkout.
- **The SKU (`default_code` in Odoo)** is the join key. Never match products by title: a marketing edit on Shopify will break the link the same afternoon.

Before turning on sync, export both catalogues and confirm every active Shopify variant has a unique, matching internal reference in Odoo. Fix missing or duplicate SKUs up front; do not try to guess them in code.

## Step 2: verify webhooks and store them before touching Odoo

Shopify expects a fast `200 OK` on webhook delivery. If your endpoint calls Odoo synchronously and Odoo is busy with month-end reporting or a large stock move, the webhook times out, Shopify retries, and you get duplicate orders.

Instead, verify the HMAC signature, record the event in PostgreSQL with a unique key, and return `200` immediately.

```python
import base64
import hashlib
import hmac

def verify_shopify_hmac(raw_body: bytes, header_hmac: str, secret: str) -> bool:
    digest = hmac.new(secret.encode("utf-8"), raw_body, hashlib.sha256).digest()
    expected = base64.b64encode(digest).decode("utf-8")
    return hmac.compare_digest(expected, header_hmac or "")

def receive_webhook(db, raw_body: bytes, headers: dict, secret: str) -> int:
    if not verify_shopify_hmac(raw_body, headers.get("X-Shopify-Hmac-Sha256", ""), secret):
        return 401
    topic = headers.get("X-Shopify-Topic", "")
    event_id = headers.get("X-Shopify-Webhook-Id", "")
    # INSERT ... ON CONFLICT (event_id) DO NOTHING makes retries harmless
    db.enqueue_event(event_id=event_id, topic=topic, payload=raw_body.decode("utf-8"))
    return 200
```

Store the raw JSON payload. When a mapping bug shows up a week later, being able to replay the exact payload from your own table saves hours of digging through logs.

## Step 3: make order creation idempotent in Odoo

Webhook IDs stop the same delivery from running twice, but Shopify can still send `orders/create` and `orders/updated` seconds apart for the same order. Your worker needs a second guard inside Odoo itself: store the Shopify order ID on a custom field on `sale.order` (for example `x_shopify_order_id`) with a unique database constraint, and always look it up before creating a record.

```python
def upsert_sale_order(odoo, shopify_order: dict) -> int:
    ext_id = str(shopify_order["id"])
    existing = odoo.search("sale.order", [["x_shopify_order_id", "=", ext_id]], limit=1)
    if existing:
        return existing[0]

    partner_id = find_or_create_customer(odoo, shopify_order["customer"])
    order_lines = []
    for item in shopify_order["line_items"]:
        product_id = find_product_by_sku(odoo, item["sku"])
        if product_id is None:
            raise ValueError(f"Unmapped SKU: {item['sku']}")
        order_lines.append((0, 0, {
            "product_id": product_id,
            "product_uom_qty": float(item["quantity"]),
            "price_unit": float(item["price"]),
        }))

    return odoo.create("sale.order", {
        "partner_id": partner_id,
        "client_order_ref": shopify_order["name"],
        "x_shopify_order_id": ext_id,
        "order_line": order_lines,
    })
```

Notice what happens when an unmapped SKU arrives: the worker raises an error, marks the queue row as `needs_review`, and alerts an operator rather than silently dropping the line or inventing a placeholder product. Silently creating products on the fly is how ERPs end up with thousands of duplicate catalogue rows.

Run the worker under a dedicated Odoo technical user whose permissions cover only sales orders, partners, deliveries and the specific stock queries it needs, never full administrator rights.

## Step 4: sync stock one way and map locations cleanly

Push available quantities from Odoo to Shopify, not the other way around. In Odoo, use the **free-to-use quantity** (on hand minus reserved for confirmed orders) for the warehouse or location that fulfils online orders, not the company-wide total across every factory or retail branch.

Two details prevent stock drift:

- **Batch updates on a short schedule** (every 2 to 5 minutes for SKUs whose stock moved since the last watermark) instead of firing an API call on every internal stock move. A single warehouse transfer can touch fifty lines; batching keeps you well inside Shopify's API rate limits.
- **Buffer fast-moving items** if you sell the same stock offline and online. Holding back a small safety margin on the storefront is cheaper than apologising for an oversold order.

## Step 5: handle refunds, cancellations and taxes explicitly

Order creation is the easy half. Accounting breaks when cancellations, partial refunds, shipping fees and payment gateway charges are treated as an afterthought.

Map three things clearly with your finance team before going live:

- **Shipping and discounts:** post them to dedicated Odoo service products so revenue, shipping income and promotional discounts land on the right general ledger accounts.
- **Tax codes:** compare the tax amount Shopify calculated against the tax Odoo computes on the order. If they differ by more than a rounding cent, flag the order for review instead of letting a silent mismatch sit until month-end close.
- **Partial refunds and restocks:** when `refunds/create` arrives, create a draft credit note in Odoo referencing the original invoice, and only trigger a return stock picking if Shopify's refund line explicitly says the item was restocked.

## Step 6: run a nightly reconciliation job

Webhooks are reliable right up until a deployment restarts or a network blip drops one. Every night, run a small read-only comparison between Shopify orders from the last 48 hours and `sale.order` records in Odoo.

```python
def reconcile_recent_orders(shopify, odoo, since_iso: str) -> list[str]:
    shopify_ids = {str(o["id"]) for o in shopify.list_orders(updated_at_min=since_iso)}
    odoo_rows = odoo.search_read(
        "sale.order",
        [["x_shopify_order_id", "in", list(shopify_ids)]],
        fields=["x_shopify_order_id"],
    )
    odoo_ids = {row["x_shopify_order_id"] for row in odoo_rows}
    missing = sorted(shopify_ids - odoo_ids)
    return missing
```

Any ID in `missing` gets re-fetched from Shopify and dropped into the same PostgreSQL queue as a normal webhook. On projects where manual order re-entry, stock updates and refund matching were replaced with this queued pipeline, the time spent on e-commerce order administration dropped by more than 70%, measured as staff hours spent keying and reconciling orders before and after over the same order volume.

## Common questions

### Should I use an off-the-shelf Shopify–Odoo app or build a small middleware?

If your store has simple single-warehouse fulfilment and standard tax rules, a well-maintained connector can get you running quickly. Once you have multi-warehouse stock rules, custom pricing, strict ERP permission boundaries or high order volume, a small Python middleware with its own PostgreSQL queue is easier to audit, debug and keep alive across Odoo upgrades.

### How do I avoid hitting Shopify API rate limits during stock syncs?

Do not push your entire catalogue every few minutes. Track the timestamp of the last stock move in Odoo, query only SKUs that changed since that watermark, and send updates using Shopify's bulk inventory mutation with backoff when the response header shows the bucket is getting full.

### What should happen when a Shopify order arrives with an unknown SKU?

Park the queued event in a review state and notify the operations queue instead of auto-creating a product in Odoo. Once someone fixes the SKU mapping in Odoo or Shopify, replay the stored event from the queue without touching the customer's order.
