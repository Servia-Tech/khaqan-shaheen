---
title: "An SMS pipeline on 10DLC: registration, consent and delivery receipts"
description: How I build a business SMS pipeline on US 10DLC numbers: brand and campaign registration, consent and opt-out handling, a queue with throughput limits, and delivery receipts that tell you what actually reached the phone.
date: 2026-12-15
type: tutorial
tags: [sms, 10dlc, messaging, python, automation]
---

# An SMS pipeline on 10DLC: registration, consent and delivery receipts

A business SMS pipeline is a queue between your systems and a messaging provider. Your ERP, store or booking system drops a message request into the queue; a sender checks consent, applies throughput limits and hands the message to the provider; the provider's webhooks report back what was delivered, what failed and who replied STOP. On US 10DLC numbers, most of the work is not code. It is registration, consent records and handling the receipts honestly.

I have built these pipelines for order updates, appointment reminders and lead follow-up, next to the WhatsApp, chat and voice agents that make up the 15+ AI systems I run. The code below is generic Python, not production code, and the steps apply to any provider that offers 10DLC numbers and delivery webhooks.

## Step 1: understand what 10DLC asks of you

10DLC means a normal ten-digit US number used for application-to-person messages. Carriers accept that traffic only from registered senders. Before the first message goes out, you register a brand (the legal business behind the messages) and at least one campaign (the use case: account notifications, customer care, marketing and so on), with sample messages and a description of how people opt in.

Three lessons from doing this more than once:

- Register the use case you actually have. A campaign described as "notifications" that then sends promotions is the fastest way to get filtered.
- Write the sample messages exactly as the system will send them, including the business name and the opt-out line.
- Plan for the review time. Registration is not instant, so start it while you build, not after.

## Step 2: make consent a record, not an assumption

Every number you text needs a consent record: when it was given, where (web form, checkout, in-store, a reply keyword), and what the person agreed to receive. Transactional messages and marketing messages are different permissions. Store them separately.

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class Consent:
    phone_e164: str          # always normalise to +1XXXXXXXXXX before storing
    scope: str               # "transactional" or "marketing"
    source: str              # "checkout", "web_form", "keyword"
    granted_at: datetime
    revoked_at: datetime | None = None

def may_send(consents: list[Consent], phone: str, scope: str) -> bool:
    for c in consents:
        if c.phone_e164 == phone and c.scope == scope and c.revoked_at is None:
            return True
    return False
```

Normalising numbers to E.164 at the point of entry matters more than it looks. The same customer typed three ways is three consent rows, and an opt-out on one of them does not stop the other two.

## Step 3: put a queue between your systems and the provider

Never let the ERP or the store call the SMS provider directly. If the provider is slow or down, an order confirmation should not fail with it, and a bulk job must not flood the account. A small table in PostgreSQL works as the queue: each request is a row with a status, an idempotency key and a send-after time.

```python
import time

RATE_PER_SECOND = 1.0   # set from the throughput your campaign was actually granted

def send_loop(db, provider):
    while True:
        job = db.claim_next(status="queued")       # SELECT ... FOR UPDATE SKIP LOCKED
        if job is None:
            time.sleep(1)
            continue
        if not may_send(db.consents(job.phone), job.phone, job.scope):
            db.mark(job.id, "blocked_no_consent")
            continue
        try:
            msg_id = provider.send(to=job.phone, body=job.body, idem_key=job.idem_key)
            db.mark(job.id, "sent", provider_id=msg_id)
        except provider.Throttled:
            db.requeue(job.id, delay_s=30)
        except provider.PermanentError as e:
            db.mark(job.id, "failed", reason=str(e))
        time.sleep(1 / RATE_PER_SECOND)
```

The idempotency key (for example `order-<id>-shipped`) is what stops a retried job from texting a customer twice. Throughput on 10DLC depends on your registration, so read the number you were given and set the limit from it rather than guessing.

## Step 4: treat delivery receipts as the truth

"Sent" only means the provider accepted the message. The delivery receipt webhook tells you whether a carrier delivered it, rejected it or could not reach the handset. Store every status change against the job, not just the last one, so you can explain what happened to a specific message a week later.

```python
FINAL = {"delivered", "undelivered", "failed"}

def on_status_webhook(db, payload):
    job = db.find_by_provider_id(payload["message_id"])
    if job is None:
        return 200                                   # unknown id: acknowledge, log, move on
    db.add_event(job.id, payload["status"], payload.get("error_code"))
    if payload["status"] in FINAL:
        db.mark(job.id, payload["status"])
    return 200
```

Watch the error codes as a trend. A sudden rise in carrier filtering usually means message content drifted away from the registered campaign, or a link shortener the carriers distrust crept into a template.

## Step 5: handle replies, STOP and HELP

Inbound messages arrive on a second webhook. STOP, UNSUBSCRIBE, CANCEL and similar keywords revoke consent immediately and get one confirmation message, then nothing more. HELP gets a short reply with the business name and how to opt out. Anything else is a real customer writing back, and it should land in front of a person or a chat agent with a human review queue behind it, never in a black hole.

The rule I hold to is simple: an opt-out is processed before the next message in the queue is sent, not in a nightly batch.

## Step 6: measure it

Four numbers tell you whether the pipeline is healthy: delivery rate, time from request to delivery, opt-out rate per template, and messages blocked for missing consent. The last one is the useful surprise. When it rises, some upstream system is collecting numbers without consent, and the pipeline caught it before a carrier did.

On the projects where reminders and order updates moved from people sending messages by hand to this kind of pipeline, the time spent on that work dropped by more than 70%, measured as staff hours on messaging before and after over the same number of orders.

## Common questions

### Do I need 10DLC registration for a small volume of messages?

If you send application-to-person messages from a standard US ten-digit number, yes. Unregistered traffic is increasingly filtered or blocked regardless of volume, so register even for a small pilot.

### Can one campaign cover both reminders and promotions?

There are mixed-use campaign types, but I keep transactional and marketing traffic in separate campaigns with separate consent scopes. It keeps filtering problems in one stream from hurting the messages customers are waiting for.

### Why use a database queue instead of a message broker?

For a few thousand messages a day, a PostgreSQL table with SKIP LOCKED is enough, easy to inspect and already backed up. A dedicated broker earns its place when volume or the number of consumers grows well beyond that.

### What should happen when the provider is down?

Nothing visible to the customer. Jobs stay queued, the sender retries with a delay, and the ERP or store carries on. Alert a person only if the oldest queued job gets older than the promise you made to customers.
