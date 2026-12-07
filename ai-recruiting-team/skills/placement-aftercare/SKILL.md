---
name: placement-aftercare
description: >
  Protects placements through the two danger windows, the notice period and the guarantee period:
  check-ins with candidate and client from acceptance to day 90, a guarantee tracker with risk
  flags, and the replacement or rebate process if someone leaves early. Use it whenever the user
  says "check in with everyone starting soon", "who's in their guarantee period", "set up check-ins
  for Priya", "day one check-in", "30-day check-in", "is anyone at risk of leaving", "Priya quit",
  "the candidate left", "we need a replacement", or right after a placement is recorded.
metadata:
  version: "2.0.0"
  department: placement-care
---

# Placement Aftercare

Most placements that fall through do so in two windows: the notice period, before day 1, and the first 90 days. Stay close in both windows and protect the fee and the relationships.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md` (`guarantee_days`, tone, `approval_style`)
   - `connections.md`
   - `playbook/lessons/placement-aftercare.md`
   - `playbook/lessons/client-<client-slug>.md` for each client in scope
   - the placements table
3. **Scope:**
   - "Everyone": every placement with `placement_status` of `pre_start` or `started`, and `guarantee_end` today or later.
   - "Priya": that one placement.
   - Right after a placement is recorded: build the schedule for that placement.

## Steps

### 1. Build the check-in schedule (once per placement)
Base the dates on the placement's `start_date` and `guarantee_end`:

| When | Who | Purpose |
|---|---|---|
| Weekly from acceptance until the start date | Candidate | Keep warm, catch counteroffers, answer questions, confirm resignation and notice |
| 2 working days before the start | Candidate + client | Confirm start time, place and contact; client: "anything you need from us?" |
| Day 1 (afternoon) | Candidate | "How was day one?" |
| End of week 1 | Candidate + client | Early issues |
| Day 30 | Candidate + client | Settling in, expectations vs. reality |
| Day 60 | Candidate + client | Performance and happiness |
| Day 90, or one week before `guarantee_end` | Candidate + client | Final check; confirm the guarantee is complete |

If two check-ins fall within a week of each other (for example, day 60 with a 60-day guarantee), merge them into one.

Skip check-ins that fall after `guarantee_end`, and add one in the final week if the guarantee is shorter than 90 days. Put the schedule in the candidate file and set the pipeline's `next_action` and `next_action_due`.
- If the calendar is connected, add reminders for the recruiter's calls.
- If email is connected, prepare message-based check-ins as drafts on their due dates.

### 2. Run the check-ins when they're due
- Draft short, personal messages per `_system/writing-style.md`. Candidate check-ins are warm and open; client check-ins are short with one question.
- Under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`), routine check-ins go automatically. Otherwise, batch the day's check-ins for one approval.
- When replies arrive (or the user pastes call notes), summarize them in the candidate file and **assess the risk**.

### 3. Guarantee tracker and risk flags
Keep a tracker (`reports/guarantee-tracker.md`, refreshed every run) with one row per placement in its guarantee window: candidate, client, start date, guarantee end, days left, fee at risk (`fee_amount` from the placements table), last check-in and its result, and a risk level.

Raise the risk to **Medium** or **High**, quoting the evidence, when:
- the candidate is unhappy with the role, the manager, the pay or the commute
- the candidate hasn't replied to 2 check-ins
- they say they're still interviewing
- the client mentions performance concerns or a restructure
- the client is late paying the invoice (cross-check `invoice_status`)
- before the start: resignation not yet handed in, a counteroffer or raise mentioned, slow replies, or the start date being pushed back

Before the start date, label the person **pre-start**, not "in guarantee". The guarantee clock starts on day one.

For High risk, alert the recruiter at once with a suggested action, such as a call with the candidate today or a coaching script, and a draft message. `morning-briefing` surfaces these items.

### 4. Guarantee complete
On `guarantee_end`, if there are no issues:
- Set `placement_status: guarantee_complete` and pipeline stage `Guarantee Complete`.
- Log it.
- Tell the user: "Priya passed her 90-day guarantee at Acme. The $19,000 fee is safe." Say "safe" only if `invoice_status` is `paid`. Otherwise: "Guarantee passed, but the $19,000 invoice is still unpaid (due 12 Jan)." Hand that to `invoicing-and-collections`.
- Hand over to `reviews-and-account-growth`. This is the best moment to ask for a review and referrals.

### 5. If someone leaves or is let go in the guarantee
1. Record the facts: last day, reason (if known), who initiated it. Set `placement_status: left_in_guarantee`.
2. Read the **client terms**:
   - replacement or refund
   - sliding-scale rebate
   - conditions, such as the invoice having been paid on time
   Calculate what the terms say, showing the working. Use only recorded terms and dates. If the terms aren't recorded, ask the user, and don't guess.
3. Draft:
   - a client message acknowledging it and setting out next steps under the terms
   - a kind check-in with the candidate, if appropriate
4. Offer to restart the search straight away:
   - reopen the job (`status: open`)
   - run `rediscover-candidates` on the original shortlist and silver medalists, which is free
   - then `source-candidates` if needed
5. The recruiter approves every client message about rebates or replacements.

## Save

- CRM per `crm_mode`:
  - placement status updates
  - pipeline stage (`Started` on day 1, `Guarantee Complete` at the end)
  - check-in notes on the candidate record
  - next actions
- Candidate file: the schedule and a dated log of every check-in and risk assessment.
- `reports/guarantee-tracker.md`, refreshed.
- `activity-log.csv`: one line per check-in sent, reply logged, risk change and status change.
- Mark `Started` on day 1 once the candidate or client confirms they started. If nobody confirms by the end of day 1, flag it. If the agency invoices on the start date, a confirmed start is the trigger: hand over to `invoicing-and-collections`.

## Human checkpoint

- Messages to clients about problems, rebates or replacements: always the recruiter's approval.
- High-risk situations: the recruiter decides the approach; you prepare it.
- Routine check-ins follow `approval_style`.

End with one ask that covers the due messages and the most useful next step, for example: "4 check-ins are due today (below). Send all? Priya also passed her guarantee, so this is a good moment to ask Acme for a testimonial."

Save corrections per `_system/learning-loop.md`: "Acme hates being emailed at 30 days, call instead" (client scope), or "skip the week-1 client check-in for small clients" (skill scope).

## Big batches

With about 10 or more active placements, hand the guarantee-tracker refresh and risk sweep to the **placement-care-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
