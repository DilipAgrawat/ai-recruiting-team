---
name: commissions-and-forecast
description: >
  Answers "what do I owe my recruiters?" and "what money is coming in?": calculates commissions from
  recorded placements using the agency's own rules, and builds a 3-month revenue and cash forecast from
  the live pipeline (stage × probability × expected fee) plus contractor margin, always showing the
  assumptions. Use it whenever the user says "calculate commissions", "what does Sam earn this month",
  "commission report", "revenue forecast", "what's coming in next month", "pipeline value", "cash
  forecast", or "are we on target".
metadata:
  version: "2.0.0"
  department: finance
---

# Commissions and Forecast

Answer two questions a founder asks every month: **"What do I owe my recruiters?"** and **"What money is coming in?"** Use real numbers and show the maths.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md` (`commission_rules`, `team`, `default_fee_pct`, `currency`, `invoice_trigger`, `payment_terms_days_perm` / `payment_terms_days_temp`; a client's own `payment_terms_days` wins), `connections.md`, and `playbook/lessons/commissions-and-forecast.md`.
3. Read the placements, pipeline, jobs, contractors and invoices tables from the CRM (or the office CSVs).
4. Ask only what's missing (at most 3 questions). Usually that's:
   - **Which period?** This month (default) · last month · this quarter · custom.
   - If `commission_rules` is empty or `TODO`, ask how commission works, give multiple-choice options (none · flat % of fee · tiered · split between two recruiters), and save the answer to `agency-profile.md`.

## Part 1: Commissions

If the founder works alone (no other recruiters in `team`), there's no commission to calculate. Say so in one line and go straight to the forecast.

### Rules
- **Commission is only earned on recorded placements.** Never project commission onto deals that haven't closed.
- Apply the agency's rule exactly. Common patterns:
  - **Flat %** of fee: `fee_amount × commission_pct`.
  - **Tiered**: e.g. 10% of fees up to $50k per quarter, 15% above. Apply the tiers cumulatively within the period stated in the rules.
  - **Splits**: when two recruiters share a placement (one found the candidate, one owns the client), split per the rule. If no split is recorded, ask.
  - **Payable trigger**: when the commission becomes payable. Use the rule (e.g. "when the client pays" or "after the guarantee period"). If the rule doesn't say, default to **when the invoice is paid**, and say so.
- **Clawbacks:** if a placement is `fell_through` or `left_in_guarantee` and a rebate was given, apply the clawback rule (ask if none is recorded) and show it as a negative line.

### Steps
1. Filter the placements in the period by the payable trigger.
2. Calculate each line: placement, client, fee, recruiter, %, commission, status (payable / pending payment / pending guarantee / clawback).
3. Write `commission_pct` and `commission_amount` back to each placement record.
4. Save `reports/commissions-<period>.md`, and a spreadsheet if a spreadsheet tool is available.

### Output
```
Commissions: November 2026
Sam Ortiz: $3,800 payable (2 placements paid) · $1,900 pending (invoice not yet paid)
Jo Kim:    $2,400 payable · −$1,200 clawback (Lee placement left in guarantee)
Total payable now: $6,200
```

## Part 2: Revenue forecast

### Default probabilities
Use these unless lessons or the profile override them. Once the agency has about 10 or more closed outcomes per stage in its own pipeline history, work out its real rates from them, show both, and offer to switch:

| Stage | Probability it becomes a fee |
|---|---|
| Submitted | 10% |
| Client Interview | 25% |
| Offer | 60% |
| Placed (not yet invoiced) | 90% |
| Sourced, Contacted, Interested, Screened | 0% (too early; listed as "pipeline depth" only) |

### Expected fee per candidate
- The job's `fee_flat`, if set.
- Otherwise the job's or client's `fee_pct` × salary. Salary is chosen in this order: the candidate's `salary_expectation`, then the job's salary midpoint `(salary_min + salary_max) / 2`.
- If none of these exist, show the line as "fee unknown" and exclude it from totals. **Never invent a number.**
- **Count only one candidate per job** for the forecast: the most advanced, or the highest probability × fee. A job only pays once. Say so in the assumptions.

### Timing (when the cash lands)
- Offer or Placed: fee date = expected start date (or offer + about 30 days if unknown) for the start-date trigger, or offer date for the offer-accepted trigger. Cash date = fee date + the payment terms (the client's own, else `payment_terms_days_perm` or `_temp`).
- Client Interview: assume about 45 days to start. Submitted: about 60 days. Note these as assumptions.
- Already invoiced and unpaid: use `invoice_due`. Mark overdue invoices as "at risk".

### Contract and temp margin
For contractors with `status = on_assignment`:
- Weekly margin = (bill_rate − pay_rate) × expected hours or days per week. Ask once for typical hours if they aren't recorded, then save as a lesson.
- Project the margin to `assignment_end` or the end of the forecast window.

### Steps
1. Build the weighted forecast by month for the next 3 months:
   - invoiced/unpaid cash
   - weighted perm fees by stage
   - contractor margin
2. Also show the **unweighted best case** and **committed** figures (invoiced + Placed).
3. Save `reports/forecast-<date>.md`. If a chart or spreadsheet tool is available, add a simple bar chart by month.
4. List **the 5 deals that matter most**: highest probability × fee. These are where the recruiter's attention pays off.

### Output
```
Revenue forecast (as of 6 Dec)
              Dec       Jan       Feb
Committed   $19,000   $16,400     —
Weighted     $4,300   $12,900   $8,100
Contract margin $6,200 $6,200  $4,800
Best case   $58,000 across 14 live deals

Assumptions: Submitted 10% · Interview 25% · Offer 60% · Placed 90% · one fee per job · net 30
Top deals: Acme Sr Backend (Offer, 60% × $19k) · Brightline Data Eng (Interview, 25% × $16.4k) …
```

Always end the forecast with the line "Want me to change any of these assumptions?". If they do, recalculate. If they want the change permanent, save it via the learning loop.

That line is the one ask. Add one next step to it only when something is urgent ("…and the Brightline invoice is 12 days overdue. Want me to chase it?"; `invoicing-and-collections`).

Typical lessons to save from corrections:
- the agency's real conversion rates (e.g. "our interview-to-offer is more like 40%")
- commission split rules
- clawback policy

Save them per `_system/learning-loop.md`, and use them in the next forecast.

## Big batches

For a full month-end or a forecast over a large pipeline, hand the calculations to the **finance-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
