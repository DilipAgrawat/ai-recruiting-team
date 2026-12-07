---
name: screening-call
description: >
  Runs the recruiter's screening calls: books them (calendar or proposed times), builds a short
  tailored question script from the candidate's scorecard gaps and motivations, and turns a
  transcript or rough notes into a clean summary that updates the candidate record (pay
  expectations, notice, right to work, motivations, deal-breakers) with a recommended next stage.
  Use it whenever the user says "book a screening call", "prep my call with Priya", "what should I
  ask this candidate", "here's my call transcript", "summarize my call with John", "phone screen
  notes", or pastes notes after a call.
metadata:
  version: "2.0.0"
  department: screening
---

# Screening Call

Get the recruiter into every screening call fully prepared, then turn whatever was said into a clean, updated candidate record within a minute of hanging up.

This skill has three parts, which can run together or separately:
- **A. Book** the call.
- **B. Prep** the question script.
- **C. Debrief**: transcript or notes → summary → record update.

Work out which part the user needs from what they say. "Book calls with the top 6" is A plus B. "Here's my transcript" is C.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md`, `connections.md`, `playbook/lessons/screening-call.md`, the **job brief**, and `playbook/lessons/client-<client-slug>.md`.
3. Find the candidate's CRM record and their notes file: the `notes_file` field, `candidates/<name>.md`, or `jobs/<job-folder>/candidates/<name>.md`. If they only exist in an import, create the record first. Read the latest **scorecard**: its gaps, the "unknown" knock-outs and the 3 suggested questions are the base of the script.
4. **Which candidate and which job?** If the name matches several people or the candidate is in several jobs, ask one multiple-choice question.
   If the candidate hasn't been screened against this job yet, run `screen-resumes` for them first. It's quick, and the script depends on the scorecard.

## Steps

### A. Book the call

1. **Calendar connected (Google or Outlook):**
   - Read the recruiter's free/busy for the next 3 working days within `working_hours` and `timezone`.
   - Pick 3 slots of 15–30 minutes. Use the length from the profile or lessons; the default is 20 minutes.
2. **Write the invitation** in the agency tone (`_system/writing-style.md`):
   - one line on the role
   - the 3 slots in the candidate's time zone if known, otherwise the agency's (with the zone named)
   - "or send me a time that suits you"
   - the booking link from `sign_off`, if the agency has one
3. **Checkpoint:** a first message to a candidate needs approval unless they're already in active conversation and `approval_style: exceptions_only`. Batch all invitations: "6 invitations ready. Send all / edit / skip?"
4. **Send:**
   - **Gmail:** send directly. Claude may ask the user to confirm each send; that's expected.
   - **Outlook:** Microsoft 365 is read-only unless an admin turned on write tools. If sending fails, create drafts or write to `outbox/`, and say once: "Your invitations are in Outlook drafts. Open Drafts and press send." Note the limit in `connections.md`.
5. **When the candidate picks a time** (check replies when the inbox is connected, or the user tells you):
   - Create the calendar event: title "Screening call: <Candidate> / <Role>", with the candidate as attendee, the phone number or video link, and the job brief link in the description.
   - Send a short confirmation. This is routine, so it goes automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`).
   - If the call is booked more than 24 hours ahead, set a reminder message for the day before.
6. **No calendar connected:** propose times from `working_hours` in the message text and ask the user to tell you the agreed time. Log it.

### B. Prep the question script

Build a one-page script, saved to `jobs/<job-folder>/interviews/<name>-screening-script.md`:

1. **Open (1 minute):** a rapport line using one real detail from their background, and the purpose and length of the call.
2. **Sell the role (2 minutes):** the 3 strongest selling points from the brief, matched to what this person seems to care about.
3. **Gap questions:** one question per scorecard gap or "unknown" knock-out, phrased openly. For example: "Tell me about the cloud setup behind your Kafka work."
4. **Motivation:** why they'd move, what would make them stay, and what their ideal next role looks like.
5. **Logistics (always ask):**
   - expected salary or rate. Ask about **current** pay only where it's legal: many US states and cities (including California, New York, Massachusetts, Illinois, Colorado and Washington) ban asking for pay history, and the EU's pay transparency rules head the same way. Where it's banned, ask only about expectations. A candidate may volunteer their current pay; record it, but never pass it to the client where the ban applies. If you're unsure of the location's rule, ask only about expectations.
   - notice period
   - work authorization, as a yes/no question
   - location and work-mode preference
   - other processes they're in and their stage
   - any other agency that has already put them forward to this client
6. **Close:** next steps and timeline, plus permission to represent them. Tell the recruiter: "If they're keen, ask for consent to submit to <client>. I'll send the written consent request after the call."
7. **Sector checks from the brief**, if it has any: for example the NMC PIN and any conditions, DBS and Update Service, and mandatory training for UK nursing; current CTC, notice and buyout for India IT; pay vs bill rate and W-2/C2C or IR35 status for contractors.
8. **Watch-outs** (2–3 bullets): anything in the scorecard worth probing, such as several short tenures (only if a lesson or the brief says tenure matters) or a salary that's probably above the range.

Never include questions about protected characteristics, such as age, family plans, religion, health, nationality beyond right to work, or plans to have children. If the brief or a lesson asks for one, leave it out and tell the recruiter why (see `_system/guardrails.md`).

### C. Debrief: transcript or notes → record

1. **Get the transcript.** It may come from a connected meeting-notes tool, an uploaded file, pasted text, or quick notes from the recruiter. If none of these are available, ask: "Paste your notes or the transcript and I'll do the rest."
2. **Summarize** in this format:
   ```
   ## Screening call — <date> — <Role> (<Client>)
   Verdict suggestion: Advance / Hold / Not a fit — one line why
   Motivation: …
   Salary: current … / expected … (currency) · Notice: … · Work auth: yes/no/unclear
   Location/work mode: … · Other processes: … · Other agencies: …
   Strengths confirmed: … (with what they said)
   Concerns: …
   Answers to gap questions: …
   Consent to submit to <client>: given / not asked / declined
   Follow-ups promised: …
   ```
3. Only record what was actually said. If something wasn't covered, write "not discussed". Never fill a gap with a guess.
   Leave out anything personal the candidate volunteered that isn't job-related (health, pregnancy or family plans, religion, age and so on). Don't record it and don't let it affect the verdict. If even the logistics would reveal it (leave dates that only make sense with the reason), record nothing about it. Tell the recruiter in one line that you left it out and why. It's the candidate's choice what to tell an employer, and when.
4. **Update the record:**
   - CRM candidate fields: `salary_expectation`, `currency`, `notice_period`, `work_authorization`, `work_mode_preference`, `last_contact`.
   - The candidate file: add the summary under "Screening notes" and "Motivations & must-haves", and add a History line.
   - **Re-score** if the call resolved knock-outs or gaps, using what the candidate said as evidence ("said on the call: built the medallion lakehouse on Databricks"). Append an updated scorecard; don't overwrite the old one.
   - **Stage:** a call that happened moves them to at least `Interested` (that's a fact, not a judgment). `Screened` waits for the recruiter's yes. If this was the first contact and they're in the UK or EU, note that the privacy notice still needs sending.
5. **Consent:** consent only counts if the candidate knows which client it's for. If the brief keeps the client confidential, the recruiter names them to the candidate privately at this stage. If the client won't allow even that, record "consent pending: client name not yet shared". If the candidate gave verbal consent to be submitted, draft the written confirmation request ("Just confirming you're happy for me to put you forward to <client> for <role>…"). Set `consent_status` only after the written yes arrives. `submit-candidate` checks this.
6. **Recommend the next stage:**
   - "Advance to Screened, ready to submit"
   - "Hold: waiting on salary flexibility from the client"
   - "Not a fit: expects $160k vs a $130k max"

## Save

- Follow the CRM rules in `_system/operating-rules.md` §5 according to `crm_mode`.
- Write the script and the summary into the candidate's file and `interviews/` folder.
- Append to `activity-log.csv`, one line each for the invitation sent, the call booked and the call debriefed.
- Update the pipeline row's `next_action` and `next_action_due`, for example "Submit to Acme · due tomorrow".

## Human checkpoint and the one ask

- Invitations to people not yet in conversation need batch approval.
- **Stage changes are the recruiter's call.** End a debrief with one ask that covers the stage and the next step, for example: "Move Priya to Screened and prepare her submission to Acme? (yes / hold / not a fit)". A yes hands over to `submit-candidate`. On "not a fit", mark `Rejected` with the reason `agency: <reason>` and offer `candidate-updates` for a kind note.

If the user corrects a script or summary ("always ask about on-call for Acme roles"), follow `_system/learning-loop.md`: save the rule with the right scope, and fix the current script or summary straight away.
