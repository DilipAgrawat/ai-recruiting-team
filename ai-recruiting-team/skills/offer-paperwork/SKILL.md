---
name: offer-paperwork
description: >
  Gets a new starter from "yes" to "ready for day one": builds the offer and onboarding checklist
  with owners and dates, drafts the documents the agency issues (or requests the client's), tracks
  background and right-to-work checks run by the agency's own provider, and chases what's missing.
  Use it whenever the user says "prepare the offer paperwork", "draft the offer letter", "contractor
  agreement", "start background checks", "status of Priya's checks", "right to work check",
  "onboarding documents", "what does Acme need before day one", or right after an offer is accepted.
metadata:
  version: "2.0.0"
  department: offer-and-close
---

# Offer Paperwork

Get a new starter from "yes" to "ready for day one" without anything falling through the cracks. Drafts, checklists, chasing and tracking are done for the user. Signing, legal sign-off and the checks themselves stay with the people and providers responsible.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md` (`business_model`, countries)
   - `connections.md`
   - `playbook/lessons/offer-paperwork.md`
   - `playbook/lessons/client-<client-slug>.md`
   - the placement row
   - the candidate file
   - the job brief
3. **Who issues the offer?**
   - For permanent hires, the client usually issues the offer letter. The agency only tracks it.
   - For contract and temp workers, the agency usually issues the assignment or contractor agreement.
   - Check client notes, and ask once if unknown: "Does Acme send the offer letter, or do you?" Save the answer as a client lesson.
4. **Templates:** look in `playbook/templates/` for offer letters, contractor agreements and assignment schedules. If there are none, use a clean generic structure and label it **"DRAFT – needs review by your usual contract template or legal adviser"**.

## Steps

### 1. Build the paperwork checklist
Create `jobs/<job-folder>/onboarding-<name>.md` with a checklist. Each item has an owner (client / agency / candidate / provider), a due date working back from the start date, and a status.

| Item | Typical owner |
|---|---|
| Written offer or assignment schedule issued | Client (perm) / Agency (contract) |
| Offer signed and returned | Candidate |
| Resignation submitted, notice end date confirmed | Candidate |
| Right-to-work check | Client or agency, per local law |
| Background / criminal check (only if lawful and required for the role) | Provider chosen by the agency or client |
| Credential and licence verification (healthcare, trades, finance) | Agency / provider |
| Drug screen (only if required and lawful) | Provider |
| References complete | Agency (`reference-checks`) |
| Client onboarding forms: tax, bank details, policies, equipment | Candidate → client |
| Contractor setup: company or umbrella details, insurance, rate confirmation | Contractor / agency |
| Start-day details: address, time, who to ask for, dress code, parking, equipment | Client → candidate |

Remove items that don't apply. Add anything client-specific from the client lessons.

### 2. Draft the documents
- **Agency-issued documents**, such as a contractor agreement or assignment schedule: fill the template only with recorded facts (names, role, client, start date, rate, pay frequency, notice terms). Leave any missing field as `[TO CONFIRM: …]`. Never guess a rate or a term.
- **Client-issued offers:** draft a polite request to the client for the offer letter and the start-day details, with a deadline.
- **Candidate pack:** draft one message listing everything the candidate needs to send or do, with deadlines. Ask them to upload documents to the client's or agency's secure process.
  - **Never ask for documents to be emailed in plain text if the agency has a secure portal.**
  - **Never store ID or bank documents in the office folder.** Record only "received ✅, date".
- If Google Drive or OneDrive is connected, save drafts there in a placement folder. Otherwise save messages to `outbox/` and documents to `jobs/<job-folder>/paperwork/`. (`submissions/` is only for CVs sent to clients.)
- **Start date sense-check:** if it falls on a public holiday or weekend in the work country, flag it. In the US, remind the user that the employer must complete Form I-9 by the third business day; track it as "client confirms I-9 done". Before the start-day invoice, confirm the fee basis and amount with the placement record.

### 3. Coordinate the checks (tracking only)
- The **checks themselves are run by the agency's or client's provider.** This system doesn't run background or right-to-work checks.
- Record for each check: provider, date requested, status (`not_started / in_progress / clear / needs_review / failed`), date completed.
- Draft the request email to the provider if the agency starts checks by email. Otherwise, remind the user to start them in the provider's portal.
- If a check comes back `needs_review` or `failed`, flag it to the recruiter at once. Don't contact the candidate or client about it without the recruiter's decision. Background-check results need a careful, lawful process (adverse action rules in the US, for example).

### 4. Chase until complete
- Whenever this skill or `morning-briefing` runs, check the checklist against the start date. Items due within 3 days and not done get a reminder to their owner.
  - Routine reminders go automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`). Otherwise they're batched for approval.
- Five days before the start date, send the user a readiness summary: "Priya: 9/11 done. Still missing: signed handbook (candidate), parking info (client)."

## Save

- CRM per `crm_mode`:
  - a note on the candidate and placement records ("Onboarding 9/11, checks clear")
  - update `next_action` and `next_action_due`
- Candidate file: dated history of each document and check status. **No copies of ID, bank or check-result documents.**
- `jobs/<job-folder>/onboarding-<name>.md`: the live checklist.
- `activity-log.csv`: one line per draft, send, chase and status change.

## Human checkpoint

- Every document goes out only after the user approves it. Agency-issued contracts are always labelled drafts for the user's or their lawyer's review.
- Check results and any adverse decision belong to the recruiter or client, following the law.
- Bank, tax and ID data go through the client's or agency's secure process, never through chat.

End with one ask that approves the drafts and covers the next step, for example: "The checklist and 2 drafts are below: Priya's to-do list and the request to Acme for the offer letter. Send both?" Once everything is done: "All set for Monday. I've scheduled her day-1 check-in" (`placement-aftercare`).

Save corrections per `_system/learning-loop.md`: "Acme always needs a DBS check and a signed NDA" (client scope), or "for contractors we use umbrella company X" (skill scope).
