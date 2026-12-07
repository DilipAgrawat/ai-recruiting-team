---
name: timesheets
description: >
  Collects contractor and temp timesheets, chases the missing ones, gets client sign-off, flags
  mistakes (hours over the booking, overlaps, overtime spikes, sums that don't add up), and produces a
  clean payroll and billing CSV for the agency's own payroll or accounting tool. It never runs payroll.
  Use it whenever the user says "chase missing timesheets", "who hasn't sent their timesheet", "get
  timesheets approved", "check this week's timesheets", "prepare payroll", "billing summary", "what do
  we bill clients this week", or drops timesheet files.
metadata:
  version: "2.0.0"
  department: staffing-ops
---

# Timesheets

Collect every timesheet, chase the missing ones, get them approved, catch the mistakes, and hand over a clean payroll and billing file. Payroll itself is run in the agency's own payroll or accounting tool.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. **Check `business_model` in `agency-profile.md`.** If it's `perm`, say: "Timesheets are for contract and temp staffing, and your agency does permanent placements only, so you won't need this. Say 'update my profile' if that changes." Then stop.
3. Read:
   - `connections.md`
   - `playbook/lessons/timesheets.md`
   - `playbook/lessons/client-<slug>.md`
   - the contractors table (`pay_rate`, `bill_rate`, `rate_unit`, `timesheet_frequency`, `last_timesheet_week`, `timesheet_status`)
   - the clients table (approver contacts)
4. **Which period?** Default to the most recent completed week (or fortnight or month, per `timesheet_frequency`). Ask only if it's ambiguous.
5. **How do timesheets arrive?** Read this from the agency notes:
   - email (PDF, photo or spreadsheet)
   - a timesheet or VMS portal export
   - an upload
   - a shared Drive folder
   If it isn't recorded, ask once, and save the answer.

## Steps

### 1. Collect
- Build the **expected list**: every contractor `on_assignment` during the period.
- Gather submitted timesheets:
  - search the connected inbox for timesheet emails in the period
  - read the Drive or OneDrive folder if connected
  - read any files the user dropped in
- Extract for each one: contractor, client, period, each day's date and hours (regular, overtime, night, weekend, holiday if used), breaks, the approver's signature or email, and notes.
- Mark each contractor `received`, `missing` or unreadable (ask for a clearer copy; its `timesheet_status` stays `missing` until a readable one arrives). Never guess hours from an unreadable sheet.

### 2. Chase missing timesheets
- Draft a friendly reminder to each `missing` contractor with the deadline the agency uses (recorded, or ask once). Example: "Hi Sam, could you send last week's hours for St Mary's by 10am tomorrow so you're paid on time?"
- These are routine, so they go automatically under `exceptions_only`, or under `routine_auto` when `timesheet_reminders` is in `auto_send`; otherwise they're batch-approved. Send a second chase on the deadline day. After that, flag the gap to the user. Never chase more than twice a day. Chases go out when this skill or `morning-briefing` runs; don't promise a time otherwise.

### 3. Check for anomalies
Flag the following, without fixing anything silently:
- hours above the booked or contracted hours, or more than the agency's overtime threshold (from lessons; default: more than 20% above the average of their last 4 periods)
- shifts that overlap another booking, or days outside the assignment dates
- missing breaks where the law requires them (just flag it; don't make legal judgments)
- weekend or holiday hours on a timesheet that doesn't use those rates
- a client approver who differs from the recorded approver
- totals that don't add up

Explain each flag in one line, for example: "Sam: 52 hrs vs usual 38. Booked 40. Check with the client before approving."

### 4. Get client approval
- For timesheets that aren't already signed off, send each client's approver one message listing their workers' hours for the period (one table per client), and ask them to reply "Approved" or note changes.
- Batch-approve these client messages unless the client lessons say they're routine.
- Record the approval (who, when, by email) and set `timesheet_status: approved`. Any disputed timesheet becomes `disputed` and is raised with the user.

### 5. Payroll and billing summary
For approved timesheets only, produce `reports/payroll-billing-<period>.csv`:
`contractor_id, full_name, client_name, period_start, period_end, regular_hours, overtime_hours, other_hours, rate_unit, pay_rate, bill_rate, currency, gross_pay, bill_amount, margin, approver, approved_date, notes`
- Calculate `gross_pay` = hours × `pay_rate`, and `bill_amount` = hours × `bill_rate`, using **recorded rates only**. Use the overtime multipliers in the client terms or lessons. If an overtime rate isn't recorded, leave the overtime amounts blank and ask.
- Add a totals row per client, and a short summary: approved, pending, disputed and missing counts.
- **Holiday pay and pay-rate rules** (UK PAYE temps accrue holiday pay; some clients pay enhanced nights or weekends): apply only the rules recorded in the profile, client terms or lessons. If none are recorded and the timesheet has nights, weekends or bank holidays, leave the enhanced amounts blank and ask once.
- **Rate caps:** if the client is an NHS trust or under a framework with a capped rate, and the recorded bill rate is above the cap, flag it. It may need an override record.
- Client invoices are made from this file by `invoicing-and-collections` (draft in QuickBooks or Xero if connected, otherwise an invoice file), and tracked so unpaid ones get chased. Offer that as the next step. The CSV is also what the user imports into their payroll tool.
- State clearly: "This is a summary for your payroll tool. I haven't paid anyone."

## Save

- CRM per `crm_mode`: update `last_timesheet_week` and `timesheet_status` per contractor, and add notes on disputes.
- Timesheet files: if a Drive folder is connected, file them as `timesheets/<period>/<contractor>.pdf`. Otherwise keep only the extracted figures. Don't store bank details.
- `reports/payroll-billing-<period>.csv` and `reports/timesheets-<period>.md` (status board and flags).
- `activity-log.csv`: one line per receipt, chase, approval request, approval and flag.

## Human checkpoint

- Client approval requests need approval unless they're routine for that client. Contractor chasers follow `approval_style`.
- Every anomaly and dispute is decided by the user or the client. Never adjust hours yourself.
- Payroll runs in the agency's payroll tool, never in this system.

End with one ask covering what needs approval and the next step, for example: "Chasers for Tom and Sam and the approval request to St Aidan's are ready below. Send all? Once St Aidan's approves, I'll build the billing file and the invoice draft."

Save corrections per `_system/learning-loop.md`: "St Mary's pays 1.5× after 40 hrs" (client scope), or "timesheets are due Monday 10am" (skill scope).

## Big batches

For about 20 or more timesheets, hand the extraction and anomaly checks to the **staffing-ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
