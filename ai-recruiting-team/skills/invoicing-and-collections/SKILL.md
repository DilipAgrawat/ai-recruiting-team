---
name: invoicing-and-collections
description: >
  Gets every placement fee invoiced on time and paid: creates invoices from the recorded placement
  (in QuickBooks or Xero if connected, otherwise as an invoice file), sends them to the client's
  finance contact after approval, tracks payment, and sends polite, escalating reminders after
  checking for guarantee-period risk. Use it whenever the user says "invoice this week's starts",
  "send the invoice for Priya", "who owes us money", "chase unpaid invoices", "any overdue invoices",
  "mark invoice paid", "create an invoice", or a placement reaches its invoice date.
metadata:
  version: "2.0.0"
  department: finance
---

# Invoicing and Collections

Get every placement fee invoiced on time and paid. Invoices come only from recorded facts. Reminders are polite, timed and never awkward.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md`: `default_fee_pct`, `payment_terms_days_perm` / `payment_terms_days_temp` (a client's own `payment_terms_days` in clients.csv wins), `invoice_trigger`, `currency`, `guarantee_days`, `sign_off`, `approval_style`.
3. Read `connections.md`, `playbook/lessons/invoicing-and-collections.md`, and `playbook/lessons/client-<slug>.md` for each client involved.
4. Read the placements table from the CRM (or `placements.csv`), the invoices table for contract/temp billing (or `invoices.csv`), and the clients table for the finance contacts.
5. Check `_system/guardrails.md` section 7: **never estimate a fee into an invoice.** If salary, fee % or start date is missing, ask for it.

## What to do

### A. Find what needs invoicing
Pick out placements where:
- `invoice_status = not_sent`, **and**
- the trigger date has arrived:
  - `invoice_trigger: start_date` → `start_date` ≤ today and `placement_status` is `started` (or the user confirms day 1 happened)
  - `invoice_trigger: offer_accepted` → `offer_accepted_date` ≤ today

Also list invoices due in the next 7 days as "coming up". When a start date has passed but nobody confirmed the start, ask: "Did Priya start at Acme on 3 March?" Never invoice a placement that may have fallen through.

### B. Build each invoice
1. **Fee:**
   - Use `fee_amount` if it's recorded.
   - Otherwise use `salary × fee_pct`, with the client's `fee_pct` from clients.csv if set, else the agency default.
   - Show the maths in a draft line, e.g. "$95,000 × 20% = $19,000".
   - Contract or temp work: the amounts come from the approved billing file that `timesheets` produces (`reports/payroll-billing-<period>.csv`), one invoice per client per period. Never bill unapproved hours. Record each one in the invoices table.
2. **Invoice number:** the next free `INV-0001` style number, or the accounting tool's own numbering.
3. **Details:** client legal name and address (ask once if missing, then save to clients), finance contact, candidate name, role, start date, fee basis, amount, currency, tax line if the agency told you its tax rule (if not recorded, ask once with the usual default prefilled: UK VAT 20% for VAT-registered agencies, India GST 18%, usually none in the US; then save it), payment terms, due date (invoice date + `payment_terms_days`), and the agency's payment details (ask once, then save to `agency-profile.md` notes; never store card or bank passwords).
4. **Create it:**
   - **If QuickBooks or Xero is connected:** create the invoice there as a **draft**, matching or creating the customer. Record its number.
   - **Otherwise:** fill `references/invoice-template.md` and save `invoices/INV-0001-<client-slug>.md`. If a PDF or Word tool is available, also make a PDF.
5. **Guarantee note:** if the agency's terms include a rebate or replacement guarantee, add one line stating it ("90-day replacement guarantee applies from the start date").

### C. Human checkpoint: approve and send
Show all invoices in one batch:

```
3 invoices ready (total $47,500):
1. INV-0012 · Acme Payments · Priya Raman, Senior Backend Engineer · $19,000 · due 2 Apr
2. ...
Send all / edit some / skip?
```

After approval:
- Email each invoice to the client's **finance contact** (`contact_role = finance`; otherwise the hiring manager, and say so) with a short, friendly note per `_system/writing-style.md`, with the invoice attached or linked. If the accounting tool can send invoices itself, use it.
- If email can only create drafts, create the drafts and tell the user where they are.
- Update placements (or the invoices table for contract/temp): `invoice_no`, `invoice_date`, `invoice_due`, and `invoice_status = sent` once the invoice has actually gone. A draft stays `not_sent` until the user confirms it's sent (drafted isn't sent). Log in `activity-log.csv`.

### D. Track payments and chase
Run this every time the skill is used, and whenever `morning-briefing` asks.

1. **Check for payments first:**
   - If an accounting tool is connected, read invoice payment status.
   - Otherwise ask: "Any of these paid since last time?" and list them.
   - Mark paid invoices `paid` with `paid_date`.
2. **Overdue:** across placements and the invoices table, if today is past `invoice_due` and the invoice isn't paid, set `invoice_status = overdue`.
3. **Guarantee check before any chase.** If the placed candidate is still inside the guarantee period, check placements and `placement-aftercare` notes for risk: a check-in flagged as unhappy, the candidate left, or the client complained. If there's risk, **don't chase**. Flag it to the recruiter: "Before I chase Acme: Priya's 30-day check-in flagged she's unhappy. Want to talk to the client first?"
4. **Reminder schedule** (relative to `invoice_due`):

| When | Tone | Message idea |
|---|---|---|
| Due − 3 days | Friendly heads-up | "Quick note: INV-0012 is due Friday. Shout if you need anything from us." |
| Due + 1 day | Polite nudge | "INV-0012 was due yesterday. Could you let me know when payment is scheduled?" |
| Due + 7 days | Firm and clear | Restate the amount and due date, ask for a payment date, offer to resend the invoice. |
| Due + 21 days | Escalate | Copy the hiring manager or founder contact, reference the agreed terms, ask for payment within 7 days. **Always needs approval**, even in exceptions-only mode. |

   - Due − 3 and Due + 1 reminders count as routine. With `approval_style: exceptions_only` they can go automatically. Otherwise batch them for approval.
   - Never send more than one reminder per invoice in 5 days. Stop chasing once the client replies with a payment date, and set a follow-up for the day after that date.
   - Past Due + 30, stop sending and recommend the recruiter calls. Draft talking points.
5. **Disputes:** if a client disputes an invoice (wrong fee, candidate left, "we never agreed to 25%"), set `invoice_status = disputed`, stop all reminders, summarize the facts from placements and clients (terms signed? fee agreed?), and hand it to the recruiter. It's a human checkpoint.

## Output to the user

```
Money check, 6 Dec
💸 To invoice: 2 placements ($31,000), drafts ready for approval
⏳ Awaiting payment: 4 invoices ($62,500), 1 due this week
🔴 Overdue: 1. Brightline Health, INV-0009, $16,400, 12 days late (reminder 2 drafted)
✅ Paid since last check: INV-0007 ($18,000)
```

End with one ask: approve the batch, plus the next step if there's an obvious one ("…then I'll update the commission sheet"; `commissions-and-forecast`).

Common lessons to save from corrections, per `_system/learning-loop.md`:
- per-client payment habits, e.g. "Brightline always pays on day 40, don't chase before day 45"
- invoice wording
- who receives invoices

## Big batches

For month-end across many placements and invoices, hand the reconciliation to the **finance-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
