---
name: fill-shifts
description: >
  Fills temp and contract shifts with the right, compliant people (skills, valid certifications,
  availability, distance, rate), sends offers in priority order, confirms bookings, and keeps
  contractors working by lining up their next assignment before the current one ends. Use it whenever
  the user says "fill these shifts", "I need 6 nurses for Saturday", "who's available tomorrow",
  "cover this shift", "redeploy", "whose assignments end this month", "find work for contractors who
  are finishing", or pastes a client's shift request.
metadata:
  version: "2.0.0"
  department: staffing-ops
---

# Fill Shifts and Redeploy

Fill shifts fast with the right, compliant people, and keep contractors working by lining up their next assignment before the current one ends.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. **Check `business_model` in `agency-profile.md`.** If it's `perm`, say: "This is for contract and temp staffing, and your agency does permanent placements only, so you won't need it. If you start placing contractors, say 'update my profile' and I'll switch it on." Then stop.
3. Read:
   - `connections.md`
   - `playbook/lessons/fill-shifts.md`
   - `playbook/lessons/client-<client-slug>.md`
   - the contractors table
   - the candidates table
   - the jobs and clients tables
4. **What's needed?** For each shift or assignment, capture:
   - client, site and address
   - role
   - date(s) and times
   - number of workers
   - required skills, certifications and licences
   - pay rate and bill rate (from the client terms or the request; never invented). If only the bill rate is known, ask for the pay rate (or use the agency's recorded margin, and show the user the rate it gives) before any offer goes out.
   - dress code, parking and contact on site
   If the user pasted a client request, extract all of this from it. Ask only for missing must-haves (at most 3 questions).

## Steps

### A. Fill shifts
1. **Build the eligible pool** from the contractors and candidates tables. Eligible means:
   - has the role skills, and **every required certification valid on the shift date**. Check `compliance-tracker` data: expired or expiring-before-the-shift items exclude the worker, with a note on why. A **missing** record is different from an expired one: list those workers as "check needed: no <item> on file" and ask the user to confirm before offering them. Often the check was done and just never recorded.
   - `availability` matches. Unknown counts as "ask".
   - within reasonable travel distance (same city or region unless the agency's lessons say otherwise)
   - not already booked at overlapping times, and not over agreed weekly hours
   - not `do_not_contact`, and not marked "do not send" for this client in their notes
   - the pay rate meets their recorded minimum rate (if recorded)
   - working-time limits: enough rest between shifts (no early start straight after a night shift) and within the weekly hours limit, unless the worker has opted out where the law allows (the UK's 48-hour opt-out, for example)
2. **Rank** the pool by:
   - previous good shifts at this client (client feedback in their notes)
   - reliability (attendance notes)
   - distance
   - fair distribution of hours
   Show the top matches, with a reason for each.
3. **Send batch offers.**
   - Draft a short offer per worker: role, client or site (if allowed), date and time, pay rate, and "Reply YES to book".
   - Use SMS if an SMS tool is connected. Otherwise use email drafts. Otherwise put copy-paste texts in `outbox/`.
   - Offer to about 2× the number of places needed, in priority waves, so the best matches get first chance:
     - wave 1: the top N
     - wave 2: the next N. You can't wait and come back by yourself, so wave 2 goes when the user says "send wave 2", or at the next check of replies. For urgent shifts (today or tomorrow), suggest sending both waves at once and booking first-come.
   - **Pool too small:** if fewer workers are eligible than there are places, say so at once with the gap ("2 eligible for 3 places") and the options: confirm a worker marked "check needed", relax a requirement with the client, or tell the client early that it can't be fully covered. Never pad a wave with someone who doesn't meet the requirements.
   - **A "no" reply** frees the slot: offer it to the next eligible worker in the same batch as any other pending messages.
   - **Checkpoint:** shift offers are routine under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`). Otherwise, approve the batch once.
4. **Confirm bookings.**
   - Book first-come by YES replies, up to the number needed. Tell the extra YES replies kindly: "Filled this time, thank you. You're first in line next time."
   - Send each booked worker a confirmation with the site details.
   - Send the client a booking summary (names, roles, times), which needs approval unless the client lessons say it's routine.
5. **Gaps.** If not every place is filled, tell the user at once with the gap and options: widen the radius, offer a higher rate (only with the user's decision), or ask the client to adjust.

### B. Redeploy contractors (run weekly, or when asked)
1. Find contractors with an `assignment_end` within the next 30 days, or a `status` of `ending_soon` or `available`.
2. **Match them to the agency's own open jobs** (jobs table, `employment_type` contract or temp) on skills, certifications, location and rate. This is free, so do it first.
3. **Live market jobs (optional, paid).** If job data sources are set (`job_data_sources`) and Apify is connected:
   - Propose a scrape of recent contract roles matching each contractor's skills and location, using the job actors in `_system/apify-actors.md`:
     - Indeed: `valig/indeed-jobs-scraper`, cap `limit`
     - LinkedIn Jobs: `curious_coder/linkedin-jobs-scraper`, cap `limitPerSource`
   - **Follow `_system/credit-guard.md` first:** estimate, recommend, ask, set `maxTotalChargeUsd`, log.
   - Use market jobs as **leads for the recruiter**. They show which companies are hiring this kind of contractor right now. Never apply on the contractor's behalf, and never send their details to a company without consent.
4. Draft a check-in to each contractor: "Your assignment at X ends on the 14th. Want me to line up your next one? Still looking for similar work and rates?"
5. Present a **redeployment board**: contractor, end date, internal matches, market leads, and a suggested next step.

## Save

- CRM per `crm_mode`:
  - bookings as contractor rows or assignment notes (client, dates, rates, status)
  - pipeline rows for contractors matched to internal jobs (stage `Interested` once they say yes)
  - `availability` and `status` updates
- Candidate files: dated notes of offers, replies, bookings and no-shows.
- `reports/redeployment-<date>.md` for the redeployment board.
- `credits-log.csv` for any paid scrape. `activity-log.csv`: one line per offer, booking, confirmation and gap alert.

## Human checkpoint

- Shift offers and confirmations follow `approval_style`. Client booking summaries need approval unless the client lessons say otherwise.
- Rate changes and any paid scrape need an explicit yes.
- Never book a worker with an expired or missing required certification, even if asked. Flag it instead (`_system/guardrails.md`).

End with one ask: approve the offers, or the next step if they're already out. For example: "8 offers are ready for Saturday's 4 nights (wave 1 below). Send them? Say 'wave 2' whenever you want the next 8 to go." Or: "4 of 6 filled. Send wave 2 now?"

Save corrections per `_system/learning-loop.md`: "never send James to St Mary's" (client scope), or "for night shifts offer the top 10 at once" (skill scope).

## Big batches

For about 10 or more shifts at once, hand the matching and ranking to the **staffing-ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
