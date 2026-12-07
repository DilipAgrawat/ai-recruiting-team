---
name: client-shortlist
description: >
  Sends a client several candidates for one role as one clean package: checks every candidate's
  consent and ownership, builds a side-by-side comparison plus individual write-ups and CVs, drafts one
  short shortlist email to the hiring manager, gets the recruiter's approval, sends it, and moves
  everyone to Submitted with chasers set. Use it whenever the user says "send Acme a shortlist",
  "present the top 3 to the client", "package my best candidates", "shortlist email", "send the client
  our best people", or wants to submit 2 or more candidates for one role at once.
metadata:
  version: "2.0.0"
  department: submissions
---

# Client Shortlist

Present a strong slate of candidates in one clean package that makes it easy for a busy hiring manager to say "I want to meet these two". The skill builds on `submit-candidate` and runs its checks for every person on the list.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`
   - `connections.md`
   - `playbook/lessons/client-shortlist.md` and `playbook/lessons/submit-candidate.md`
   - the **job brief**
   - `playbook/lessons/client-<client-slug>.md`
   - the client record
3. **Who's on the shortlist?**
   - If the user named people, use them.
   - Otherwise, propose the candidates at stage `Screened` for this job, ranked by score and screening notes (best 3–5), and ask: "Shortlist these 4? (yes / change)".
   - Hiring managers rarely want more than 5. If the user picks more than 6, suggest sending the best 5 now and holding the rest in reserve.

## Steps

### 1. Run the submission checks for each candidate
For every person, apply `submit-candidate`'s readiness check and steps 1–2. Check the client's signed terms once for the whole shortlist.
- **Duplicate and ownership check:** already submitted to this client? Another agency involved? Duplicate records?
- **Consent:** `consent_status = submit_ok:<this client>` within 30 days. Anyone without consent gets the consent request in one approved batch.
- **Readiness:** salary, notice and right to work known. Someone who needs sponsorship for a job that offers none is held back like a missing consent, unless the recruiter says otherwise.

Show a readiness table:
```
Candidate        Consent   Ownership   Salary/Notice   Ready?
Priya Raman      ✅        ✅          ✅              ✅
Leo Park         ⏳ asked  ✅          ✅              waiting on consent
Sam Ortiz        ✅        ⚠️ sent to Acme 2026-08 (Data Eng)   recruiter to decide
```
Never include anyone in the package until their consent is recorded and any ownership conflict has been cleared by the recruiter. Offer to send the shortlist now with the ready candidates and add the others the moment they're ready.

### 2. Build the package
For **3 or more** candidates, hand the write-ups and CV formatting to the **submissions-agent**, one candidate each, then merge the results.

1. **Individual write-up and branded CV** for each candidate, using `submit-candidate` step 3–4 and its `references/cv-template.md`. Save to `jobs/<job-folder>/submissions/`.
2. **Comparison summary** (one page), with a column per candidate. Every cell is factual; no "best/worst" labels on people.

   | | Priya Raman | Leo Park | Maya Chen |
   |---|---|---|---|
   | Headline | Sr Backend, 7y | Backend, 5y | Platform, 8y |
   | Must-have 1 (Java 5y+) | ✅ 7y | ✅ 5y | ✅ 8y |
   | Must-have 2 (Kafka) | ✅ led migration | partial | ✅ |
   | Strong plus (AWS) | — | ✅ | ✅ |
   | Salary expectation | $150k | $138k | $158k |
   | Notice | 4 weeks | 2 weeks | 6 weeks |
   | Standout | p99 latency −40% | fastest start | most senior |

   Same rules as `submit-candidate`: expectations rather than pay history where that's banned, and nothing personal that isn't job-related.
3. **Recruiter's recommendation:** 2–3 lines on who to meet first and why, based only on evidence. This is the recruiter's opinion to approve or edit.

Save the comparison to `jobs/<job-folder>/submissions/shortlist-<date>.md`. If a docx or PDF capability is available, produce `shortlist-<date>.docx` or `.pdf` as well.

### 3. The shortlist email
Keep it short and scannable (`_system/writing-style.md`):
```
Subject: Shortlist: Senior Backend Engineer (3 candidates)

Hi Dana,

Here are 3 strong people for the Senior Backend role:
1. Priya Raman: 7y Java, led a Kafka migration at scale. $150k, 4 wks notice.
2. Maya Chen: 8y platform, strongest on AWS. $158k, 6 wks.
3. Leo Park: 5y, solid all-rounder, can start in 2 wks. $138k.

My pick to meet first: Priya, closest match to your must-haves.
Comparison, write-ups and CVs attached. Could you share thoughts by Thursday? I can hold Tue/Wed afternoon for first interviews.

<Sign-off>
```
- If the calendar is connected, propose real interview windows from the recruiter's free time.
- Attachments: Gmail can attach files. Microsoft 365 can't, and is read-only unless an admin enabled writes, so share a Drive or OneDrive link or create a draft, and tell the user once where the files are.

### 4. Approval and send (checkpoint)
Show the email, the comparison and the file list, then ask: "Send to Dana / edit / hold?"
- Send only after approval. With Gmail, Claude may ask for a confirmation per send.
- Without email connected: write everything to `outbox/` and the `submissions/` folder, and tell the user what to send.

### 5. Update everything
For each candidate sent:
- pipeline `stage = Submitted`, `stage_date = today`, `next_action = "Chase <client> feedback"`, due in 2 working days
- add to the candidate file
- add a line to `activity-log.csv`

Send each candidate a short "you've been put forward" confirmation. It's routine, so it's automatic under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`); otherwise it's batched for approval.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Keep a copy of exactly what was sent (email text plus file names) in `submissions/shortlist-<date>.md`, as proof of introduction.

## Human checkpoint

Consent for every candidate, ownership conflicts decided by the recruiter, and the recruiter's yes before sending. "Send to Dana / edit / hold?" is the one ask. After sending, say what happens next in one line: "Sent. I'll chase Dana on Thursday if there's no reply." Chasing is handled by `interview-feedback`, and booking by `schedule-interviews`.

When the user corrects the package ("Dana only wants 3 candidates, no comparison table", "Acme wants salary as total comp"), save it as a `client:<slug>` lesson per `_system/learning-loop.md` and rebuild the package now if needed.
