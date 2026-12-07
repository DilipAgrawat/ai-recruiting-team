---
name: offer-and-close
description: >
  Protects the fee at the offer stage: tracks each finalist's expectations and competing offers,
  prepares offer numbers and negotiation talking points, spots counteroffer and dropout risk with
  coaching scripts, and, when an offer is accepted, records the placement (fee, guarantee end date)
  and starts the paperwork, invoice and aftercare chain. The recruiter leads the negotiation. Use it
  whenever the user says "Priya got an offer", "help me close this", "prep the offer call", "what
  should we offer", "competing offer", "counteroffer", "is this candidate at risk", "offer accepted",
  "placement made", or "we placed [name]".
metadata:
  version: "2.0.0"
  department: offer-and-close
---

# Offer and Close

This stage protects the fee. Know what every finalist wants before the offer lands, prepare the recruiter with numbers and scripts, catch the warning signs early, and once someone says yes, record the placement properly.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`, especially `default_fee_pct`, `guarantee_days`, `invoice_trigger` and `currency`
   - `connections.md`
   - `playbook/lessons/offer-and-close.md`
   - the job brief (salary range, package, selling points)
   - `playbook/lessons/client-<client-slug>.md`
   - the candidate file `jobs/<job-folder>/candidates/<name>.md`
3. **Which candidate and job?** If unclear, list candidates at stages `Client Interview` or `Offer` as options.
4. **Client terms:** look up `fee_pct`, `guarantee_days` and `payment_terms_days` in the clients table. Client terms override the agency defaults. If no fee is recorded for this client, ask. Never assume one. If the recorded terms are marked as agency defaults not yet agreed with the client, use them but label them that way in the placement checklist, so the user can confirm or correct them in the same reply.

## Modes

Pick a mode based on what the user says. Modes often overlap (an offer arriving with a counteroffer risk is B plus C). Do all that apply in one reply, with the offer brief first.
- **A. Offer readiness:** a finalist is in the late interview stages.
- **B. Offer prep:** an offer is coming or has arrived.
- **C. Risk check:** something feels off, or this is a routine sweep.
- **D. Offer accepted:** record the placement.

## Steps

### A. Offer readiness (run for every candidate in the final round)
1. Build an **Offer Readiness card** in the candidate file from screening notes, emails and call transcripts:
   - current salary and package (only if the candidate shared it, and only where lawful to ask; some places ban salary-history questions, so check `countries`)
   - expected salary, minimum acceptable, notice period, earliest start
   - other processes and competing offers (company, stage, amount if known, deadline)
   - top 3 motivations for moving, and deal-breakers
   - who else influences the decision (partner, current boss)
2. Mark every unknown field. Draft a short message or call script to fill the gaps, for example: "Before Acme's final round, quick check: where are you with other interviews, and what number would make this a clear yes?" Route it through the outreach approval checkpoint.

### B. Offer prep
1. Collect the facts: the client's offer (base, bonus, equity, benefits, start date), the job brief's range, and the candidate's expectations. **Use only recorded numbers.** If a number is missing, ask for it.
2. Produce an **offer brief**:
   - **Gap analysis:** offer vs. expectation, by base, total cash and package, as a table.
   - **Likely outcome:** accept, negotiate or decline, with the reasons drawn from their stated motivations.
   - **Talking points for the client**, if the offer is below expectations: market evidence. Use salary benchmark data from `add-a-job` if it exists. If live data is needed, offer a Glassdoor/LinkedIn Jobs benchmark run per `_system/apify-actors.md`, after `_system/credit-guard.md`. Then the candidate's competing position and the cost of losing them.
   - **Talking points for the candidate:** total package value, growth, the motivations this role meets, and a timeline.
   - **Recommended ask and walk-away point** for the recruiter to decide on.
3. Draft both messages: the offer email to the candidate (if the agency relays offers) and the client reply. Present them at the checkpoint.

### C. Counteroffer and dropout risk
1. Score risk as **Low / Medium / High** using the signals in the table. Cite the evidence for each signal you find.
2. For Medium or High, give the recruiter a **coaching script**. For example, the counteroffer conversation: "If your manager offers more money tomorrow, what changes about the reasons you wanted to leave?" Remind the candidate of their own stated motivations, in their words. Also recommend a next step, such as a call today or an earlier start date.
3. Run this sweep for every candidate at `Offer` or `Placed` with a `start_date` in the future whenever this skill or `morning-briefing` runs. `morning-briefing` surfaces High risks.
4. **Keep a backup warm.** Where dropout is common (India IT, where long notice periods and counteroffers lead many accepted offers to fall through; any notice period of 8+ weeks; any High risk), suggest keeping the next-best finalist warm until the start date, with an honest "you're our strong second choice" update. For India, also note notice buyout options and plan regular check-ins through the notice period.

| Signal | Weight |
|---|---|
| Slow replies or silence for 48+ hours after being responsive | High |
| Mentions the current employer "will be upset" or wants to "talk to my boss" | High |
| A competing offer with a deadline before ours | High |
| Main motivation was money only | Medium |
| A long notice period (8+ weeks) | Medium |
| Partner or family hesitation mentioned | Medium |
| Changed expectations late | Medium |
| In another process at final stage, even without an offer yet | High |
| Current employer has hinted at a raise or promotion | High |

### D. Offer accepted: record the placement
1. Confirm the facts with the user in one checklist:
   - candidate
   - client
   - role
   - accepted date
   - start date
   - **salary** (the base used for the fee, per the client terms)
   - currency
   - fee %
   - recruiter
2. Calculate and show the working:
   - `fee_amount = salary × fee_pct / 100`. If the client has a flat fee, use `fee_flat` instead. Check the fee basis in the profile or the client's terms (first-year base, annual CTC, total package), and say which one you used.
   - **Contract or temp placement:** there's no one-off fee. Record pay rate, bill rate, rate unit and the margin per hour or day, add the person to `contractors`, and hand over to `timesheets` instead of a perm invoice.
   - `guarantee_end = start_date + guarantee_days`
   - `commission_amount` per the agency's `commission_rules`, if they're clear. Otherwise leave it for `commissions-and-forecast`.
3. Create the placements row:
   - `placement_status: pre_start`
   - `invoice_status: not_sent`
   - `invoice_date` = start date or accepted date, per `invoice_trigger`
4. Move the pipeline stage to `Placed`.
5. For other candidates still active on this job, offer to update them via `candidate-updates`, after approval.
6. **Run the placement-made chain**, with one progress line each:
   1. `offer-paperwork`
   2. `invoicing-and-collections` (invoice scheduled)
   3. `placement-aftercare` (check-in schedule and guarantee tracker)
   4. `commissions-and-forecast`

## Save

- CRM per `crm_mode`:
  - Offer readiness fields go in the candidate notes.
  - Update the pipeline stage (`Offer` when an offer is made, `Placed` on acceptance).
  - Write the placements row on acceptance.
  - If the candidate declined: `Rejected` with the reason `candidate: <why>`.
- Candidate file: the Offer Readiness card, the offer brief and the risk score history, appended with dates.
- `activity-log.csv`: one line per action, for example "offer brief prepared" or "placement recorded PL-0007".

## Human checkpoint

- The recruiter leads all negotiation. You prepare the numbers, scripts and drafts. Nothing goes to the client or candidate without approval.
- Placement figures must be confirmed by the user before the placement is written. Never estimate a salary or fee.
- If the client asks for something unlawful, for example to reduce an offer because of a protected characteristic, flag it and stop (see `_system/guardrails.md`).

End with one ask: the decision the recruiter must make, plus the most useful next step. For example: "Recommend asking Acme for $165k with a $5k sign-on as the fallback. Want me to draft the note to Dana, and a 10-minute call script for Priya today to get ahead of a counteroffer?" After a placement: "Placement recorded. The confirmation, invoice and check-ins are drafted below. Approve them?"

If the user corrects you ("this client never moves on base, push the sign-on bonus instead"), follow `_system/learning-loop.md`: save a client-scoped rule and redo the brief.

## Big batches

For a sweep across many pending offers or starts (about 8 or more), hand the risk check to the **closing-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
