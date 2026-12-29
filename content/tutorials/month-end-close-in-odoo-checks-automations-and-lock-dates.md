---
title: "Month-end close in Odoo: the checks, automations and lock dates I use"
description: How I run a predictable month-end close in Odoo for a manufacturing business: a pre-close script that finds unposted entries and unreconciled bank lines, stock valuation checks, accrual drafts, a human sign-off step and lock dates that stop late edits.
date: 2026-12-29
type: tutorial
tags: [odoo, erp, accounting, month-end, python, automation, postgresql]
---

# Month-end close in Odoo: the checks, automations and lock dates I use

A clean month-end close in Odoo comes from doing the same checks in the same order every month, and from letting a script do the boring part. My close has five stages: a pre-close script that lists what is still open, bank and payment reconciliation, a stock valuation check against the general ledger, accruals and deferrals posted from drafts, and finally a lock date so nobody can quietly change a closed month.

I run Odoo for a manufacturing group in the UAE, next to the 15+ AI systems that feed it supplier bills, sales leads and expense claims. Automation upstream makes the close easier, but it also means more entries arrive without a human typing them. The close is where you catch what those systems got wrong before it reaches a management report. The code below is generic Python against Odoo's external API, so it works on most recent versions with small field-name changes.

## Step 1: agree what "closed" means before the first month

Most painful closes I have seen fail on definitions, not on software. Before automating anything, write down with the finance lead:

- **The close calendar.** Which working day the operational cut-off happens (last invoices, last receipts, last deliveries), which day finance reviews, and which day the period is locked.
- **Who owns each check.** Bank lines belong to the accountant, stock valuation to the inventory controller, intercompany balances to whoever runs the group entities.
- **What is allowed after cut-off.** Usually only adjusting journal entries by finance, nothing from operations.

Put this in a one-page document and link it from the script output. When someone asks in month three why their bill cannot be posted, the answer is already written.

## Step 2: run a pre-close script that lists what is still open

The single biggest time saver is a script that runs on the last day of the month and every morning of the close, and posts a short list of open items to the finance channel. It answers "what is left?" without anyone opening ten menus.

```python
import xmlrpc.client
from datetime import date

URL, DB = "https://erp.example.com", "production"
USER, KEY = "close-bot@example.com", "api-key-from-vault"

common = xmlrpc.client.ServerProxy(f"{URL}/xmlrpc/2/common")
uid = common.authenticate(DB, USER, KEY, {})
models = xmlrpc.client.ServerProxy(f"{URL}/xmlrpc/2/object")

def count(model, domain):
    return models.execute_kw(DB, uid, KEY, model, "search_count", [domain])

period_start, period_end = "2026-12-01", "2026-12-31"
in_period = [("date", ">=", period_start), ("date", "<=", period_end)]

checks = {
    "Draft journal entries in period":
        count("account.move", in_period + [("state", "=", "draft")]),
    "Unreconciled bank statement lines":
        count("account.bank.statement.line", in_period + [("is_reconciled", "=", False)]),
    "Vendor bills without a bill date":
        count("account.move", [("move_type", "=", "in_invoice"),
                               ("state", "=", "draft"), ("invoice_date", "=", False)]),
    "Receipts done but not billed":
        count("purchase.order", [("invoice_status", "=", "to invoice")]),
    "Deliveries done but not invoiced":
        count("sale.order", [("invoice_status", "=", "to invoice")]),
}

for name, n in checks.items():
    print(f"{'OK ' if n == 0 else 'OPEN'}  {n:>4}  {name}")
```

The script uses a dedicated integration user with read-only accounting rights. It never posts or deletes anything. That matters: a close helper with write access is one bad domain filter away from posting a month of drafts.

I also add one check per upstream automation. For the OCR pipeline that reads supplier bills, the check is "drafts created by the OCR user and not reviewed". For the sales agent, it is "quotations created by the agent with no salesperson assigned". Each automated source gets its own line, so a broken integration shows up as a number that does not go down.

## Step 3: reconcile bank and payments first

Bank reconciliation goes first because almost every later number depends on it. Unmatched receipts make receivables look overdue, and unmatched payments make payables look unpaid.

What works for me:

- **Import statements daily, not monthly.** Twenty lines a day are easy to match; six hundred on the 31st are not.
- **Use reconciliation models for the repeat cases**: bank charges, card settlement fees, standing payments to the same vendor. Each model you add removes a manual match every month.
- **Keep a suspense rule, and clear it before lock.** Lines nobody can identify go to a suspense account with a note, and the pre-close script counts what is left in that account.

## Step 4: check stock valuation against the ledger

In a manufacturing business, the stock valuation report and the inventory accounts in the general ledger should agree. When they do not, the cause is almost always one of three things: a manual journal entry posted to a stock account, a product category with the wrong valuation setting, or a manufacturing order closed with components that were never consumed.

A short query makes the difference visible. I run it on a read-only database replica, never on production during working hours:

```sql
-- Stock valuation layers vs. GL balance on stock valuation accounts
SELECT 'valuation layers' AS source, ROUND(SUM(value)::numeric, 2) AS amount
FROM stock_valuation_layer
WHERE create_date < '2027-01-01'
UNION ALL
SELECT 'general ledger', ROUND(SUM(aml.balance)::numeric, 2)
FROM account_move_line aml
JOIN account_move am ON am.id = aml.move_id
WHERE am.state = 'posted'
  AND aml.date < '2027-01-01'
  AND aml.account_id IN (SELECT id FROM account_account WHERE code LIKE '1301%');
```

Replace the account code with your stock valuation accounts. If the two numbers differ, filter journal items on those accounts for entries that did not come from a stock move. Fix the cause, not just the balance: a correcting entry without a root cause comes back next month.

## Step 5: post accruals and deferrals from drafts, with a human sign-off

Accruals are where automation should prepare and a person should decide. My pattern:

1. The script creates **draft** accrual entries for goods received but not billed, using the receipt value from Step 2.
2. Recurring items such as rent, licences and insurance use Odoo's deferred expense features, so they spread automatically and do not need a monthly entry.
3. The accountant reviews the drafts in one list view, edits what is wrong and posts. Nothing in this step posts automatically.

Each draft carries a reference back to its source document. When an auditor asks where an accrual came from, the answer is one click away instead of a spreadsheet hunt.

## Step 6: lock the period

Once the finance lead signs off, set the lock dates in the accounting settings. I set the lock for non-advisers first, so operations can no longer post into the closed month, and the hard lock later once the management pack is approved. Odoo then refuses to post or change entries dated in the locked period, which is exactly the control you want.

The pre-close script gets one last check: it confirms the lock date equals the last day of the closed month and warns if anyone has moved it backwards.

## What changed after making this routine

The real gain was predictability rather than speed. The close stopped depending on one person remembering every menu, open items became visible days before cut-off instead of on the last afternoon, and daily statement imports plus the script's counts removed most of the chasing that used to fill the last week of the month. If you want a number for your own team, log the hours spent on close tasks for two months before and after the change and compare them as a percentage.

## Common questions

### Can Odoo close the month fully automatically?

Not safely. The checks, counts, draft accruals and reminders can be automated. Posting adjustments and setting the lock date should stay with a person who understands the numbers, because that is the step auditors will ask about.

### Should the close script have write access to accounting?

No. Give it a dedicated read-only user and an API key stored in a vault. If you want it to create draft accruals, use a second user with rights limited to draft journal entries in one journal, and never the administrator account.

### What is the most common reason the stock valuation does not match the ledger?

Manual journal entries posted directly to stock valuation accounts. Block those accounts for manual entries where your version allows it, and add a pre-close check that counts any that slipped through.

### How long should a month-end close take?

It depends on volume and entities, but the goal is that the close is boring: the same list every month, shrinking day by day, ending with a lock date. If the list surprises you on the last day, fix the daily habits, not the close.
