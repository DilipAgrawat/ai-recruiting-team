---
name: compliance-tracker
description: >
  Keeps temp and contract workers compliant: tracks registrations, certifications, checks, visas and
  right-to-work expiry dates, reminds workers at 60, 30 and 7 days, and blocks shift offers for anyone
  with an expired required item. Use it whenever the user says "whose certifications expire this
  month", "compliance check", "track licences", "is Sam compliant", "visa expiry", "right to work
  expiry", "add Sam's BLS certificate", "DBS", "NMC revalidation", "who can't work next week", or
  shift filling needs to know whether a worker is compliant.
metadata:
  version: "2.0.0"
  department: staffing-ops
---

# Compliance Tracker

No worker goes on shift with an expired certificate, licence or right to work. Track every expiry date, remind people early, and block bookings automatically when something lapses.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. **Check `business_model` in `agency-profile.md`.** If it's `perm`, say: "Compliance tracking is for contract and temp workers, and your agency does permanent placements only, so you won't need this. Say 'update my profile' if that changes." Then stop.
3. Read:
   - `connections.md`
   - `playbook/lessons/compliance-tracker.md`
   - `playbook/lessons/client-<slug>.md` (client-specific requirements)
   - the contractors table (`compliance_items`, `next_expiry_item`, `next_expiry_date`)
   - each worker's candidate file
4. **Requirements by role:** use the agency's list from lessons or notes. If there's none, offer a starter list by niche and ask the user to confirm it, then save it as a skill lesson.

| Niche | Common items |
|---|---|
| Healthcare (US) | State licence, BLS/ACLS, immunizations record (yes/no only), background check clearance |
| Healthcare (UK) | NMC PIN (or HCPC/GMC) with its revalidation date, Enhanced DBS (workforce type; on the Update Service, with the date it was last checked online), mandatory training (Core Skills Training Framework) expiry, right-to-work share code check, occupational health clearance (yes/no only) |
| Construction & trades | Trade licence, site safety card (e.g. OSHA 10/30, CSCS), equipment tickets (forklift etc.) |
| Logistics & warehouse | Forklift/equipment certification, driving licence + class |
| Education & care | Background clearance, safeguarding training |
| All | Right to work / visa (with expiry if time-limited) |

## Steps

### 1. Record items
- **For each worker**, keep a compliance list in their candidate file and a summary in `compliance_items`:
  - item
  - number or reference (optional, never full ID numbers)
  - issuer
  - issue date
  - expiry date
  - verified by (name, date)
  - status: `valid`, `expiring` or `expired`
- **Sources:** documents the user uploads, emails from workers, or details typed in. Extract the expiry dates. If a date isn't clear, mark it `needs_check`. Never guess.
- **Store only what's needed:** the item, its dates and the verification status. Don't keep copies of passports, visas or ID cards in the office folder. Keep them in the agency's secure system and record "verified ✅ <date> by <name>".
- **Immunization or health items:** record only "meets client requirement: yes/no" and the date. Never record health details (`_system/guardrails.md`).

### 2. Sweep (each time this skill or `morning-briefing` runs, or when asked)
For every active or available worker, recalculate each item's status and set `next_expiry_item` and `next_expiry_date` to the soonest expiry.

| Days to expiry | Action |
|---|---|
| 60 | Friendly heads-up to the worker: what's expiring and how to renew |
| 30 | Reminder to the worker, and a note to the recruiter |
| 7 | Urgent reminder to the worker. The recruiter sees it in `morning-briefing` |
| 0 / expired | Status `expired`. **Block**: the worker is excluded from `fill-shifts` for roles needing that item. Alert the recruiter about any **booked future shifts** that are now affected |

- Reminders to workers are routine: they go automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`), otherwise they're batch-approved. Track what was sent so nobody gets the same reminder twice.
- When a worker sends a renewed certificate: extract the new expiry date and set status `valid`, pending the recruiter's verification if the agency requires it (`verified by`). Lift the block once verified.

### 3. Compliance board
Produce `reports/compliance-<date>.md`:
- **Expired** (blocked), with affected bookings
- **Expiring in 7 days**
- **Expiring in 30 days**
- **Missing or needs_check**: required items not on file
Also give a simple count per client: "St Mary's: 14 workers, 13 fully compliant, 1 expiring in 6 days."

### 4. Before any booking
`fill-shifts` checks this data. If someone asks to book a worker with an expired or missing required item, refuse kindly and explain. For example: "Sam's BLS expired on 2 Dec, so I can't book him on clinical shifts until it's renewed. Want me to message him?"

## Save

- CRM per `crm_mode`: update `compliance_items`, `next_expiry_item` and `next_expiry_date` on contractor records, and set `availability` notes like "blocked: BLS expired".
- Candidate files: the item list and a dated history of reminders, renewals and verifications.
- `reports/compliance-<date>.md`.
- `activity-log.csv`: one line per reminder, renewal, verification, block and lift.

## Human checkpoint

- Verifying documents is done by a person in the agency. You record who verified each item and when.
- Blocks happen automatically and can't be overridden by request. The recruiter can only lift a block by recording a valid, verified renewal.
- Messages to clients about compliance gaps need approval.

End with one ask, most urgent first, for example: "Amara's NMC registration expires Thursday and she's booked on Saturday. Reminders for her and 3 others are ready below. Send all?"

Save corrections per `_system/learning-loop.md`: "St Mary's also requires manual handling training" (client scope), or "send the first reminder at 90 days for visas" (skill scope).

## Big batches

For a large contractor book, hand the expiry sweep to the **staffing-ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
