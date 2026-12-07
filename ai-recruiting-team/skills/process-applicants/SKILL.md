---
name: process-applicants
description: >
  Handles inbound job applications end to end: collects new applications from the inbox, job-board
  notifications, the ATS or a dropped folder of CVs, matches each to the right job, removes
  duplicates, saves the candidate, sends a short acknowledgement so nobody is ghosted, screens them,
  and tells the recruiter who to call today. Use it whenever the user says "process today's
  applicants", "check new applications", "go through the inbox for CVs", "who applied to the [role]
  job", "acknowledge applicants", "import these applications", or drops a batch of applications.
metadata:
  version: "2.0.0"
  department: sourcing
---

# Process Applicants

Turn the daily flood of applications into a short list of people worth calling, and make sure every applicant hears back. Nobody gets ghosted.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`: `email_tool`, `approval_style`, `tone`, `sign_off`, `countries`
   - `connections.md`
   - `playbook/lessons/process-applicants.md`
   - the list of **open jobs** and their briefs
3. **What period?** By default, process everything since the last run. Find the last run's date in `activity-log.csv` (action "process-applicants"). If there's no previous run, use the last 7 days and say so.

## Steps

### 1. Collect new applications
Check every connected source:

| Source | How |
|---|---|
| **ATS** (`crm_mode: ats`) | New applicants or candidates attached to open jobs since the last run |
| **Email** (Gmail/Outlook) | Search the inbox for application emails since the last run: job-board notifications (Indeed, LinkedIn, ZipRecruiter, Seek, Reed, Totaljobs and others), "application for", "CV", "resume", or messages with CV attachments. Read the attachments (PDF/Word). |
| **Files** | A folder or files the user dropped in, or a Drive/OneDrive folder named in `connections.md` |
| **Job-board exports** | A CSV the user uploads |

If a job-board notification contains only a link and no CV, still save the person (name, job, board, link; `notes`: "CV needed"), acknowledge them through the board's own messaging if they gave no email, and note it: "3 Indeed applications only show a link. Download those CVs from Indeed, or forward them to me." This is one of the few manual steps, and it's worth saying why.

### 2. Match each application to a job
Use the job title in the subject, the board reference, or the text of the cover note. If it's unclear, match on the closest open job by skills and flag it as "best guess".

Applications for a **closed** job: still save the person and screen them against similar open jobs.

### 3. Remove duplicates and check for blocks
1. Check whether the person is already in the CRM, by email, LinkedIn URL, or name plus phone. If so, update the record and note "re-applied" or "sent an updated CV". Tell the recruiter if they're already in an active process. Write them a personal line instead of the standard acknowledgement. Re-score only on new information, and combine it with the old evidence: a shorter new CV doesn't erase what the old one showed.
2. If they're `do_not_contact`, don't send an acknowledgement. They applied, so keep the application and flag it for the recruiter to decide.
3. Spot obvious spam or bots and set them aside. Don't delete them.

### 4. Save
Create or update each candidate:
- `source = inbound`, with `source_detail` = the board name or "email"
- `consent_status = contact_ok`, since applying implies contact is fine for that job
- pipeline row at stage `Interested` for the matched job
- the CV saved as `jobs/<job-folder>/candidates/<name>.md` (parsed), with the original file kept in that folder if possible

### 5. Screen
Score each applicant with the `screen-resumes` rubric. For big piles, use its fast knock-out pass first and fully score only those who pass or are unknown. For 20 or more, hand them to the **screening-agent** in batches. Band them Strong, Possible or Unlikely.

Also check every applicant against **other open jobs**, because applicants often fit a different role better.

### 6. Acknowledge every applicant
Write a short acknowledgement (25–50 words, in the agency's tone): thank them, name the role, say what happens next and when.

- With `exceptions_only`: send acknowledgements automatically. They're routine.
- With `routine_auto`: send them automatically only if acknowledgements are listed in `auto_send`; otherwise batch them.
- With `every_batch`: show them in one batch for "send all".
- Never promise an interview.

Unlikely applicants don't get a rejection at this stage. The recruiter decides that (see the checkpoint). Their acknowledgement just says "we'll be in touch either way".

## Human checkpoint

Show the result and let the recruiter decide:

```
Processed 37 new applications (since Tuesday)
Senior Backend Engineer: 21 → ✅ 4 Strong · 🤔 6 Possible · ❌ 11 Unlikely
Warehouse Supervisor: 14 → ✅ 2 Strong · 🤔 3 Possible · ❌ 9 Unlikely
Also: 2 better fits for other jobs · 3 already in your pipeline · 2 spam set aside
Acknowledgements: 35 sent
Top picks:
1. Lena Park (Backend) — 82 — 6 yrs Java, Kafka at Shopify, Austin
...
Call Lena and Tom today if you can; strong applicants are usually talking to other agencies too.
→ Who should I invite to a screening call? I can also send kind "not this time" notes to the 20 Unlikely.
```

Lead with the Strong applicants and how fresh they are. Good applicants are often off the market within about 10 days, so speed on the best few matters more than anything else here.

- **Invitations:** hand over to `screening-call` / `schedule-interviews`.
- **Rejections:** hand over to `candidate-updates`. It writes the notes, which need approval, and marks the candidates `Rejected` with the reason.

## Save (activity)

- Add one `activity-log.csv` line per application processed and per acknowledgement sent.
- Write a summary to `jobs/<job-folder>/applicants-<date>.md`.

## Feedback and learning

If the recruiter disagrees with the sorting ("applicants without a degree are fine for the warehouse role"), follow `_system/learning-loop.md`: save the rule, then re-screen the batch.
