---
name: crm-cleanup
description: >
  Keeps the agency's data complete, deduplicated and lawful: backfills unlogged activity from emails
  and calendar, merges duplicate records (with confirmation), closes or updates stale pipeline rows,
  runs consent and retention reviews, and handles deletion and opt-out requests immediately. Use it
  whenever the user says "clean up the database", "clean my CRM", "find/merge duplicates", "log my
  activity", "update the CRM from my emails", "my pipeline is out of date", "GDPR clean-up", "data
  retention", "delete this candidate's data", "a candidate asked us to delete their details", or another
  skill finds duplicate or stale records.
metadata:
  version: "2.0.0"
  department: data-and-reporting
---

# CRM Cleanup

Keep the agency's data complete, deduplicated and lawful. This is the work recruiters hate and never do, so it should feel effortless: the team finds the problems and proposes the fixes, and the recruiter confirms.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md` (`crm_mode`, `countries`, `team`), `connections.md`, `_system/guardrails.md` sections 2 and 4, `_system/data-model.md`, and `playbook/lessons/crm-cleanup.md`.
3. **Deletion requests jump the queue.** If the user says a candidate asked to be deleted or to stop being contacted, go straight to section D.
4. Otherwise ask one question if they didn't say: **What should I clean?** Everything (recommended monthly) · Activity logging only · Duplicates only · Stale pipeline only · Privacy and retention review only.

## A. Backfill missing activity (logging)

Goal: the CRM should reflect what actually happened, even when recruiters didn't log it.
1. If email is connected, read **sent** and **received** messages since the last cleanup (default: the last 14 days) with candidates or client contacts, matched by email address against the CRM.
2. If the calendar is connected, read past events whose attendees include candidates or clients: screening calls, interviews.
3. For each interaction that has no matching line in `activity-log.csv` or the ATS activity history, propose an activity: date, channel, a one-line summary, candidate or job.
4. Suggest stage updates the evidence supports:
   - outreach sent → Contacted
   - positive reply → Interested
   - interview event happened → Client Interview
   - candidate declined → Withdrawn, with the reason quoted
5. Show a compact table ("Found 23 unlogged activities and 6 stage updates. Apply all?"). Apply after a yes. Update `last_contact` and `stage_date`.

Never put email bodies into the CRM. Log only a one-line summary. Never log personal or sensitive content.

## B. Find and merge duplicates

1. Match candidates on:
   - **Strong match (auto-propose):** same email, same LinkedIn URL, or same phone.
   - **Possible match (ask):** same full name plus same current company, or same name plus same city with overlapping work history.
2. For each group, propose a **merged record**:
   - keep the record created first (earliest `created`; if that's unknown, the lowest ID)
   - take the most recent value for each field
   - combine skills and tags
   - keep the full history from both
   - keep the **strictest** consent: if either record is `do_not_contact` or `withdrawn`, the merged record is too
3. Show the groups ("12 duplicate groups: 9 strong, 3 possible. Here's each merge; approve all / review the possibles one by one?") and merge after confirmation.
   - ATS mode: if the connector can't merge, list the pairs for the user to merge in the ATS and say exactly how many.
   - Merge candidate files in `jobs/*/candidates/` and `candidates/`.
   - Repoint pipeline rows to the kept ID.
4. Also check jobs and clients for duplicates (same company spelled differently, e.g. "Acme" vs "Acme Payments Inc.").

## C. Fix stale pipeline

1. Find pipeline rows that are not closed (not Rejected, Withdrawn, Started or Guarantee Complete) with no stage change and no activity in **21+ days** (or the threshold set in lessons).
2. Find rows on jobs that are `filled` or `closed` but still active.
3. Propose for each: close as Rejected or Withdrawn with a reason, move to On Hold, or set a next action. Group by job so the recruiter can decide in bulk, e.g. "Brightline Data Engineer is filled: close the 7 other active candidates as 'Rejected: role filled' and send them a kind update?"
4. Apply after confirmation. Offer to hand the closed candidates to `candidate-updates` so nobody is ghosted.
5. Flag missing key fields on active candidates (no email, no location, no salary expectation) as a short to-do list. Don't spend credits enriching them without the credit guard.

## D. Privacy: consent, opt-outs, retention, deletion

### Deletion or opt-out request (do immediately)
1. Find **every** record of the person: candidates, pipeline, files, notes, shortlists and submissions, reports, activity lines, outbox drafts, and the request itself. In ATS mode, use the ATS. List the places you can't reach (email, Drive, a job board, a client who received their CV) so the user can handle those.
2. Stop all scheduled outreach and follow-ups to them right away.
3. **Opt-out** ("stop contacting me"): set `do_not_contact = yes` and keep only the minimum needed to honor it (name and email, with the reason "opted out <date>").
4. **Deletion** ("delete my data"):
   - Show the user exactly what will be removed. This is a confirmation checkpoint.
   - Then delete or anonymize: replace personal fields with "Deleted on request <date>", remove files, and keep only a suppression entry: their row in the candidates table with the plain email, `do_not_contact = yes` and the name "Deleted on request <date>". Keep the email plain, because the other skills' duplicate checks match on it, and this is what stops them being re-sourced.
   - If they ask where their details came from, answer from `source` and `source_detail` in the reply. If it isn't recorded, leave a blank for the user to fill.
   - Apply the strictest privacy rules that could cover the person (for example UK GDPR for a UK candidate of a US agency).
   - If the person was placed and invoices reference them, keep the minimum the finance records legally need, anonymized where possible, and tell the user that's what you've done.
5. Draft a short confirmation to the person ("Done, your details have been deleted and you won't hear from us again.") for approval.
6. Log the request and the action in `activity-log.csv` without personal details: "Deletion request processed for C-0042".

### Retention review (monthly or when asked)
1. Use the agency's retention period from lessons or the profile. If none is set, recommend one by country, ask the user to confirm, and save it. For example: EU/UK, review candidates with no contact or consent refresh in 24 months; elsewhere, 36 months.
2. List candidates past the period who were never placed and have no active pipeline.
3. Offer two options:
   - send a **consent refresh** ("Still happy for us to keep your details?") and delete non-responders after 30 days
   - anonymize now
4. Act only after confirmation. Record the outcome.

### Consent hygiene
- Flag EU and UK sourced candidates who were contacted without `privacy_notice_sent = yes`. Fix this on the next contact.
- Flag submitted candidates with no matching `submit_ok:<client>` consent and tell the recruiter. This is a guardrail breach to fix, not something to hide.

## Output to the user

```
Database health check: done
📝 Logged 23 missing activities · updated 6 stages
👯 Merged 9 duplicates (3 possibles need your eye)
🧊 14 stale candidates: proposals ready, grouped by job
🔒 2 opt-outs honored · 41 EU candidates due a consent refresh
Data quality: 92% of active candidates have email + location (was 81%)
```

End with one ask covering the confirmations still needed and the next step, for example: "3 possible duplicates need your eye (below), and the 14 stale candidates are grouped by job. Approve these? Then I'll send the closed ones a kind update."

Save lessons from corrections per `_system/learning-loop.md`, for example:
- "treat 30 days as stale, not 21"
- "never auto-close candidates on retained searches"
- the agency's retention period

For regular hygiene, offer once: "Want me to run this clean-up on the first Monday of every month?"

## Big batches

For a large database (about 500 records or more), hand the duplicate and stale-record scan to the **ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
