---
name: reference-checks
description: >
  Gets references done in days: collects referee details with the candidate's consent, sends
  structured reference requests, chases non-replies, checks the referees are who they say they are,
  and turns the answers into a short summary with any flags for the recruiter. Use it whenever the
  user says "run references for Priya", "do reference checks", "send reference requests", "chase the
  referees", "summarize the references", "has the reference come back", or a client asks for
  references before an offer.
metadata:
  version: "2.0.0"
  department: offer-and-close
---

# Reference Checks

Get references done in days, not weeks. Collect the details, ask the right questions, chase politely, and hand the recruiter a clear summary.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md` and `connections.md`
   - `playbook/lessons/reference-checks.md`
   - the job brief, for the must-haves to verify
   - `playbook/lessons/client-<client-slug>.md`
   - the candidate file
3. **How many references, and what kind?**
   - Use the client's requirement if it's recorded in the job brief or client notes.
   - Otherwise default to 2: at least one direct manager from the last 3 years.
   - **UK health and social care:** references must cover the most recent employment, and any previous work in health or care, as the regulators require (CQC Schedule 3 for providers; the NHS Employment Check Standards for NHS work). Explain any gaps.
   - Ask only if the client specified something unusual.
4. **Format:** emailed questionnaire (default) or a phone reference, where the user calls and you prepare the script and write up their notes.

## Steps

### 1. Get referee details and consent
- Draft a message to the candidate asking for referees (name, title, company, relationship, dates worked together, email, phone) and explicitly asking for consent to contact them. Remind them to give the referees a heads-up.
- Send it after approval, or automatically if `approval_style: exceptions_only` and the agency treats it as routine.
- When the candidate replies, record the referees in the candidate file and set "reference consent: yes, <date>".
- **Check the referee is real.** A manager reference from a personal email address (Gmail, Outlook.com), a referee whose title or dates don't fit the CV, or a phone number that's a mobile with no company link deserves a quick check: the company's switchboard, or the referee's public professional profile. Fake referees are a known scam. Flag what doesn't fit; don't accuse.
- **Never contact a referee without that consent.** Never contact the candidate's current employer unless the candidate explicitly agrees.

### 2. Send the reference requests
- Build the questionnaire from `references/reference-questions.md`:
  - the core questions, plus
  - 2–3 role-specific questions that verify the job brief's must-haves (for example, "How hands-on was she with Kafka?")
- Draft one email per referee: short, personal, a clear time ask ("5 minutes"), and options to reply by email or book a quick call.
- Send after approval. Log each send.

### 3. Chase
- No reply after 2 working days: send a short nudge. After 4 working days: a final nudge, and alert the recruiter.
- If a referee is unreachable after 5 working days, ask the candidate for an alternative. Draft that message.
- These chases are routine, so they go automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`).

### 4. Summarize
When responses arrive, by email reply or the user's call notes, write a **Reference Summary** for each referee:
- Who they are, their relationship and dates, and whether they confirm the candidate's title and dates.
- Strengths, with quotes.
- Development areas, with quotes.
- Answers on the role-specific must-haves.
- "Would rehire?" answer.
- **Flags**, each with the exact words:
  - discrepancies with the CV (dates, title, responsibilities)
  - hesitation, or a refusal to rehire
  - vague or evasive answers
  - conflicts between referees

  A referee who only confirms dates and title is usually following company policy. That isn't a flag. Note it, and suggest a second, more personal referee if the client needs more.

Then write an **overall verdict** for the recruiter: Clear / Minor concerns / Significant concerns. One line of reasoning, plus suggested follow-up questions for the candidate if there are flags.

Rules for the summary:
- Never record or pass on protected-characteristic information, health details or anything unrelated to the job, even if the referee volunteers it. Leave it out of the summary and the files.
- Never invent or soften what a referee said. Quote them accurately.

### 5. Client copy
If the client wants the references, prepare a client-ready version, once the candidate has agreed to be put forward to that client (`submit_ok:<client>`):
- The referees' facts and quotes. Your flags and verdict are internal notes for the recruiter, so leave them out. If there are open flags, hold the client copy until the recruiter has dealt with them.
- Referee contact details removed unless the agency shares them.
- Neutral, professional tone.

## Save

- CRM per `crm_mode`: add a note to the candidate record ("References: 2/2 received, verdict Clear"), and update `next_action` and `next_action_due` in the pipeline row.
- Candidate file: referees, consent date, each response or call note (with anything not job-related removed first), and the summary.
- `jobs/<job-folder>/submissions/references-<name>.md` for the client version.
- `activity-log.csv`: one line per request, chase, response and summary.

## Human checkpoint

- Outreach to referees and the candidate needs approval, unless the chase is routine under `exceptions_only`.
- The recruiter decides what flags mean and whether the client copy goes out. Never send the client copy without approval.
- If a reference raises something serious, such as dishonesty, misconduct or a safety concern, flag it straight away and wait.

End with one ask, for example "References are clear. Send the client copy to Acme and prepare the offer brief?" or "One flag on dates. Want me to draft a question for Priya?"

Save corrections per `_system/learning-loop.md`. That might be a client-scoped rule ("Acme wants 3 references, including one peer") or a skill-wide one ("always ask about reliability for temp roles").

## Big batches

When 5 or more reference responses come in at once, hand the summaries to the **closing-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
