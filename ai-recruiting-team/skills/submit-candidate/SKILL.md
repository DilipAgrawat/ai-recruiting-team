---
name: submit-candidate
description: >
  Puts one candidate in front of a client, properly: checks for duplicate submissions and ownership
  (to protect the fee), gets and records the candidate's written consent, writes a sharp write-up
  mapped to the job's must-haves, produces a branded CV with contact details removed, gets the
  recruiter's approval, then sends it to the hiring manager and updates the pipeline. Use it whenever
  the user says "submit Priya to Acme", "send this candidate to the client", "put John forward",
  "prepare a submission", "format this CV for the client", "write up this candidate", "anonymize this
  CV", or "get consent to submit".
metadata:
  version: "2.0.0"
  department: submissions
---

# Submit Candidate

Get a strong candidate in front of the client fast (ideally within a day of the screening call, before another agency does), safely and looking great. The submission should make the hiring manager want to interview this person, and it should protect the agency's fee.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md` (`submission_format`, `sign_off`, tone)
   - `connections.md`
   - `playbook/lessons/submit-candidate.md`
   - the **job brief**
   - `playbook/lessons/client-<client-slug>.md`
   - the client record (hiring manager name and email, `terms_signed`)
   - the candidate file, with scorecard, screening notes and assessment
3. Check the agency's CV template in `playbook/templates/`. If there isn't one, use `references/cv-template.md`.
4. **Readiness check.** If anything is missing, tell the user and offer to fix it first:
   - The candidate has been screened, with a screening call or at least a strong CV score. If not, suggest `screening-call`.
   - Salary expectation, notice period and work authorization are known. If not, ask the recruiter, or draft a quick question to the candidate.
   - Client terms are signed (`terms_signed`). If not, warn: "Acme's terms of business aren't recorded as signed. Submitting without terms can put your fee at risk. Continue anyway?"

## Steps

### 1. Duplicate and ownership check (protects the fee)

- Search the pipeline and activity log: **has this candidate already been submitted to this client**, for this or any other role, by this agency, and when?
- Search the CRM for duplicate records of the same person (by email, LinkedIn URL, or name plus company). Merge them first.
- Check the screening notes for "other agencies". If the candidate hasn't been asked, include the question in the consent message (step 2): "Has any other agency or the company itself already sent your details to Acme in the last 12 months?"
- **Conflict found:** stop and tell the recruiter exactly what was found, for example "Submitted to Acme for Data Engineer on 2026-08-14 (no response)". Let them decide.

### 2. Right-to-represent consent

The rule (`_system/guardrails.md` §3): **no CV goes to a client without the candidate's written consent for that client.**

- If `consent_status` is already `submit_ok:<this client>` and was given within the last 30 days, continue.
- Otherwise draft a short consent request, which needs approval because it confirms a client name:
  > Hi Priya, great speaking today. Just confirming you're happy for me to put you forward to **Acme Corp** for the **Senior Backend Engineer** role (salary range $140–160k, hybrid Austin). Could you also confirm no one else has sent your CV to Acme recently? A quick "yes" is perfect.
- Send it via Gmail (directly; Claude may ask per send) or Outlook (drafts or `outbox/` if write access isn't enabled; say so once).
- **When the reply arrives** (check the inbox if connected, or the recruiter pastes it):
  - Set `consent_status = submit_ok:<client-slug>`.
  - Save the date and the quoted reply in the candidate file.
  - Note the answer about other agencies.
  - If they say no, stop and mark `Withdrawn` or `On Hold` with the reason.
- When the request goes out, set `consent_status = submit_requested:<client-slug>`.
- While waiting, do steps 3–4 so the submission is ready the moment consent arrives.

### 3. The write-up (the most important part)

Write it with `references/cv-template.md`. Base every line on recorded facts only: CV, scorecard, screening notes, assessment.
- **Headline:** role-relevant title plus years.
- **Why they fit this role:** 3–5 bullets mapped **directly to the brief's must-haves**, each with evidence ("Led Kafka migration handling 2M msgs/day at a fintech, 2021–23").
- **Key achievements:** 2–3, with numbers where the CV has them.
- **Motivation:** why this role, in the candidate's own reasons from the call.
- **Logistics:** salary expectation, notice, location and work mode, work authorization (yes/no), other processes ("in final stages elsewhere" is useful urgency, if true). Give expectations, not current pay, where pay-history questions are banned (see `screening-call`). Leave out anything personal that isn't job-related, even if it's in the call notes (health, pregnancy, family, age, religion). Availability is shared only as a date or notice period.
- **Recruiter's note:** one honest line, including any gap and how it's mitigated.
- **Never invent or inflate.** Apply lessons, for example a client who wants a salary breakdown.

### 4. The formatted CV

Follow `submission_format`:
- **`anonymized_template`** (default): use the agency template. Remove phone, personal email, home address, personal links and photo. Keep the name unless the agency anonymizes names too (lesson or profile). Add the agency header and footer: name and contact of the recruiter.
- **`original_no_contacts`:** keep their layout but strip the contact details.
- **`original`:** use the original file, after consent.

Never change job titles, dates, employers or qualifications.

**Output file:**
- If a Word or docx capability is available, produce `jobs/<job-folder>/submissions/<Candidate>-<Client>-<Role>.docx`.
- Otherwise produce a clean PDF if possible, and as a last resort markdown.
- Always keep a markdown copy of the write-up.

### 5. Recruiter approval (checkpoint)

Show the write-up in full, a one-line description of the CV file, and the cover email to the hiring manager:

```
To: Dana Lee (Acme, Hiring Manager)
Subject: Priya Raman, Senior Backend Engineer
Hi Dana, I'd like you to meet Priya… [3–5 lines: headline fit, 2 standout points, availability, suggested next step with 2 proposed interview windows if calendar connected]
Attached: write-up + CV
```

Then ask: "Send to Dana / edit / hold?" Never send before consent is recorded **and** the recruiter says yes.

### 6. Send and update

- Send to the hiring manager, with the CV attached if the email tool supports attachments.
  - Gmail can attach files. Microsoft 365 write actions don't support attachments.
  - If attachments aren't possible, upload the CV to Google Drive or OneDrive and share a link, or create a draft and tell the user to attach the file from `submissions/`.
- **Update** once it has actually gone (for a draft, when the user confirms it's sent):
  - pipeline `stage = Submitted`, `stage_date = today`
  - `next_action = "Chase Acme for feedback"`, `next_action_due` = 2 working days
- Confirm to the candidate that they've been submitted. This is a routine update, so it goes automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`).

For 3 or more submissions at once, use `client-shortlist` instead, or hand the write-ups to the **submissions-agent**.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Candidate file: a "Submissions" entry with date, client, role and the consent quote.
- Store the files in `jobs/<job-folder>/submissions/`.
- Add `activity-log.csv` lines for consent requested, consent received and submitted.

## Human checkpoint

Consent from the candidate, then approval from the recruiter. Both are required, every time. Put everything into one ask: the consent request, any warning (such as unsigned terms) and the submission. For example: "Send Nina the consent request now, and send this to Dana as soon as she replies yes? (yes / edit / hold)". A yes is the recruiter's approval. When written consent arrives, send the submission unchanged without asking again, and tell the user it's gone. If anything in it changed, ask again. After sending, confirm in one line and say what happens next, for example: "Sent. I'll chase Dana on Thursday if there's no reply." Chasing is handled by `interview-feedback`, and booking by `schedule-interviews`.

When the user edits the write-up or CV, look for patterns ("lead with the salary line", "Acme wants a 3-line summary only") and offer to save them per `_system/learning-loop.md`, with the client or general scope. Apply corrections to this submission immediately.
