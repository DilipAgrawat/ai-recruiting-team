---
name: recruiting-dashboard
description: >
  Shows the numbers that run a recruiting business (activity, funnel conversion, time-to-fill, fees
  placed, invoiced and collected, credit spend), per recruiter and per job, compared with the previous
  period, with 2–3 insights that say what to do next, plus a chart or spreadsheet when those tools
  exist. Use it whenever the user asks for a "weekly dashboard", "KPIs", "our numbers", "how did we do
  this week", "recruiter performance", "conversion rates", "time to fill", "how's the [job] going",
  "monthly report", "pipeline report", or "show me a chart".
metadata:
  version: "2.0.0"
  department: data-and-reporting
---

# Recruiting Dashboard

Show the founder the numbers that run a recruiting business, honestly, with comparisons and one or two insights that tell them what to do next.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md` (`team`, `currency`, `business_model`), `connections.md`, and `playbook/lessons/recruiting-dashboard.md`.
3. Data sources: the CRM (or office CSVs) for candidates, pipeline, jobs, placements and contractors, plus `activity-log.csv` and `credits-log.csv`. Use email or the CRM activity history where available for contact and response counts.
4. Ask only what's missing, at most one question, and only if they didn't say:
   - **Period:** this week (default, Monday to today) · last week · this month · last month · custom.
   - **Scope:** whole agency (default) · one recruiter · one job · one client.

## The KPIs

Use the definitions in this table so numbers stay comparable from week to week.

| KPI | Definition |
|---|---|
| New candidates | Candidates created in the period (by source) |
| Contacted | Candidates moved to Contacted (first outreach sent) |
| Response rate | Replies ÷ first outreach sent in the period. Count positive replies separately |
| Screened | Moved to Screened |
| Submissions | Moved to Submitted |
| Interviews | Moved to Client Interview (first rounds; extra rounds counted separately) |
| Offers | Moved to Offer |
| Placements | Moved to Placed |
| Submission → interview % | Interviews ÷ submissions over a **rolling 30 days** (weekly numbers are too small) |
| Interview → offer % | Offers ÷ interviews, rolling 30 days |
| Offer → accept % | Placements ÷ offers, rolling 30 days |
| Time-to-fill | Days from job `opened` to the candidate's `offer_accepted_date`, for jobs filled in the period. Report the median and the range |
| Time-to-submit | Days from job opened to first submission |
| Revenue placed | Sum of `fee_amount` for placements accepted in the period |
| Revenue invoiced | Invoices sent in the period |
| Cash collected | Invoices paid in the period |
| Overdue | Total unpaid past due, as of today |
| Contract margin | (bill − pay) × hours or days for the period, if contract business |
| Open jobs / jobs at risk | Open jobs; "at risk" = no submission in 14 days, or open 45+ days |
| Credit spend | Per tool from `credits-log.csv`, against budget |

**Small numbers:** most small agencies have small numbers. When a rate's denominator is under about 10, show the raw counts ("1 of 3 submissions got an interview") rather than a percentage, and don't call a change from 1 to 2 a trend.

Stage-movement counts come from stage-change history: the pipeline `stage_date` plus `activity-log.csv`. If the history is incomplete, say: "Some stage moves weren't logged before <date>, so the numbers may be low." Then offer `crm-cleanup` to backfill.

Records created on the office's setup date are **imports, not activity**: leave them out of this period's counts, and skip ▲/▼ comparisons until there's a full earlier period to compare with. If the history can't prove a stage move, don't count it; say how much is missing in one line.

## Steps

1. Calculate every KPI for the period **and the previous equal period**. Show the change with arrows: ▲ up, ▼ down, ▬ flat.
2. Break down by recruiter (`owner`) and by job.
3. Find **2–3 insights** that point at an action. Examples:
   - "Response rate fell from 31% to 18%: the new outreach template may be the cause. Want me to A/B test the old one?"
   - "Brightline's Data Engineer role has 6 submissions and 0 interviews: the brief or the client may be the problem."
   - "Sam's submissions are high but interview rate is 12%; screening may need tightening."
   Only state insights the data supports, and quote the numbers.
4. Visualize, if a tool is available:
   - If a spreadsheet tool is available: `reports/dashboard-<date>.xlsx`, with a summary tab, a by-recruiter tab, a by-job tab and a funnel chart.
   - Or an HTML page `reports/dashboard-<date>.html` with simple bar and funnel charts. Use plain HTML and CSS, no external libraries required, and colors that read in light and dark mode.
   - Always save a markdown version too: `reports/dashboard-<date>.md`.
5. Log the report in `activity-log.csv`.

## Output to the user

```
Week 49 (1–6 Dec) vs last week
Activity   New 64 ▲12 · Contacted 48 ▲6 · Replies 15 (31%) ▲4pts
Funnel     Submitted 9 ▬ · Interviews 5 ▲2 · Offers 2 ▲1 · Placed 1 ▬
Rates (30d) Sub→Int 41% · Int→Offer 35% · Offer→Accept 75%
Speed      Median time-to-fill 34 days (3 jobs filled)
Money      Placed $19,000 · Invoiced $35,400 · Collected $18,000 · Overdue $16,400
Spend      Apify $11/$30 · Apollo 310/1,000

By recruiter: Dana 6 subs / 1 placement · Sam 3 subs / 0
Jobs at risk: Brightline Data Engineer (open 52 days, no interview yet)

💡 Interview rate on Brightline is 0/6. Worth a calibration call with their hiring manager. Want me to draft the agenda?
📄 Full dashboard saved (spreadsheet + chart).
```

End with one ask: the action from the top insight ("Want me to draft the agenda?"). This replaces the separate 👍/👎 question; mention a backfill only in the data-gaps line, not as another question. The first time, add: "Want this every Monday morning?" Set up a scheduled task if the app supports it; otherwise remind them they can say "weekly dashboard".

Save lessons from corrections per `_system/learning-loop.md`:
- KPIs to add or drop
- their targets (e.g. "target 10 submissions a week per recruiter"). Once a target is saved, show progress against it every time
- preferred format

## Big batches

For a large pipeline or a long period, hand the number-crunching to the **ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
