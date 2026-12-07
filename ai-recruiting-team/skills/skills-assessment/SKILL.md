---
name: skills-assessment
description: >
  Creates a short, fair, role-specific skills check (questionnaire, take-home, live exercise or case
  study) with a marking rubric, sends it to chosen candidates after approval, tracks who has done it,
  and marks the answers with quoted evidence so the recruiter can decide. Use it whenever the user says
  "create a skills test", "make an assessment", "send Priya a take-home", "technical test",
  "score these test answers", "mark this assessment", "case study for the sales role", or
  "questionnaire for applicants".
metadata:
  version: "2.0.0"
  department: screening
---

# Skills Assessment

Give the agency a fair, quick way to check real skills before submission. The test is role-specific and scored against a rubric agreed in advance, with every mark backed by evidence from the candidate's answer.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md`, `connections.md`, `playbook/lessons/skills-assessment.md`, the **job brief**, and `playbook/lessons/client-<client-slug>.md`.
3. Check `jobs/<job-folder>/assessments/` for an existing test for this job. If one exists, reuse it unless the user wants a new one. Every candidate for a role should take the same test so results are comparable.
4. **Is a test worth it here?** Passive candidates who were headhunted rarely agree to a test before they've met anyone, and a long take-home loses good people. Recommend tests mainly for applicants, high-volume roles, or when the client asks for one. For sourced senior people, suggest a live exercise at interview instead. Say this in one line if the user is about to test headhunted people; it's their call.
5. Ask only what's missing, at most 3 questions, multiple choice:
   - **Format:** short written questionnaire (10–20 minutes, default) · take-home task (1–2 hours) · live exercise for the interview · case study.
   - **Who's it for:** the shortlisted candidates (default) or every applicant who passed knock-outs.
   - **Does the client want to see or approve the test first?** Default: no.

## Steps

### 1. Design the test
Build it from the brief's **must-haves** and **strong pluses** only. Every question must test something the job actually needs.

- **Questionnaire:** 5–8 questions, mixing practical scenarios ("A customer says… what do you do?") and short applied tasks. Avoid trivia that can be looked up.
- **Take-home:** one realistic task that mirrors week-one work, with a clear brief, deliverable, time guide and submission instructions. Never ask for unpaid work the client could actually use. Keep it clearly hypothetical.
- **Live exercise:** a prompt plus what a strong answer looks like, so the interviewer can run it.
- **Case study:** a short scenario, 3 questions, and the data needed.

Tailor by niche. Examples:
- tech: code review of a snippet, a debugging scenario, system-design questions
- sales: discovery questions, objection handling
- finance: a reconciliation scenario
- healthcare: triage scenarios, within scope of practice only
- trades and logistics: safety and procedure scenarios

### 2. Write the scoring rubric
Save it with the test, but never send the rubric to candidates. For each question:
- what is being tested (the brief criterion)
- points
- what a 0 / partial / full answer looks like, with concrete markers
- red flags, which are job-related only

Total 100 points. Set the pass line, default 60, and tell the recruiter it can be changed.

**Fairness checks before finalizing:**
- every question is tied to a job requirement
- no culture-specific references that need local knowledge the job doesn't need
- reasonable time
- an accessibility line in the instructions: "If you need adjustments, such as extra time or a different format, just let me know."

Save to `jobs/<job-folder>/assessments/<role-slug>-test.md` and `<role-slug>-rubric.md`.

**Checkpoint:** show the test and rubric to the recruiter: "Here's the test (8 questions, about 15 minutes) and how I'll mark it. Good to go / change something?"

### 3. Send it
1. Write a short invitation in the agency tone (`_system/writing-style.md`):
   - why they're being asked
   - how long it takes
   - the deadline (default 3 working days)
   - how to submit: reply by email, or a shared doc link if Google Drive or OneDrive is connected
   - the adjustments line
2. Batch approval: "Test invitations for 6 candidates are ready. Send all / edit / skip?"
3. Send:
   - **Gmail:** send directly. Claude may ask for confirmation per send.
   - **Outlook:** Microsoft 365 is read-only unless admin-enabled, so create drafts or write to `outbox/` and say once where they are.
4. Record `next_action: "Assessment due <date>"` on each pipeline row.

### 4. Track completion
- With the inbox connected: look for replies and attachments from those candidates, and save the answers to `jobs/<job-folder>/assessments/answers/<name>.md` (or the original file).
- At the deadline, draft a friendly one-line nudge for anyone who hasn't submitted. It's routine, so it's automatic under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`), otherwise batched for approval.
- Without email: ask the user to drop in the answers.

### 5. Score the answers
For each submission:
- Mark every question against the rubric, with **quoted evidence** from the answer for every mark.
- Record the total, pass or below the line, the 2 strongest answers, the 2 weakest, and 2 follow-up questions for the interview.
- Apply `_system/guardrails.md`. Grammar, accent-like spelling or writing style must not cost points unless written communication is a stated must-have. Then score it only against the rubric's communication criterion.
- **AI-written answers:** don't accuse anyone. If several answers read as generic, note "answers are generic and lack specifics. Probe live." Never claim certainty that AI was used.
- If a submission seems to be someone else's work or is incomplete, say so plainly and leave the judgment to the recruiter.

For more than 10 submissions, hand the scoring to the **screening-agent** with the rubric, then merge the results.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Add an **Assessment** section to each candidate file with the score, the per-question marks with evidence, and the follow-ups.
- The pipeline's `score` stays the CV score. Put the assessment result in the candidate file's Assessment section, and mention it in `next_action` ("Test 74/100, passed: decide on submission"). New applicants who aren't in the database yet get a candidate record first.
- Append to `activity-log.csv` for test sent, test received and test scored.

## Output to the user

```
Assessment results: Customer Success Manager (Brightline), 5 of 6 submitted
1. Maya Chen — 86 — excellent churn-save scenario, clear prioritisation
2. Leo Park — 71 — solid, weaker on data questions
3. …
Not submitted: Tom Reyes (nudged yesterday)
```

## Human checkpoint and the one ask

The recruiter decides who advances; the test score is evidence, not a verdict. End with one ask, for example: "Maya and Leo passed. Want me to get their consent and prepare their submissions to Brightline?" A yes hands over to `submit-candidate`, which runs its own consent and readiness checks. Rejections go through `candidate-updates` after approval.

If the user corrects the test or the marking ("too hard for mid-level", "Q3 doesn't matter for this client"), follow `_system/learning-loop.md`: save the rule (scope: this job, this client, or all), and update the test or re-mark now.
