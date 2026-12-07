---
name: screen-resumes
description: >
  Turns a pile of CVs or applicants into a ranked, evidence-backed shortlist: parses each CV into a
  clean candidate record, applies knock-out checks, scores each person against the job brief with
  quoted evidence, writes screening questions, and saves everything to the CRM. The recruiter makes
  the final call. Use it whenever the user says "screen these CVs/resumes", "rank these candidates",
  "who's the best fit", "score the applicants", "shortlist", "parse this CV", "does this person fit",
  "re-score the pipeline", or drops CV files (PDF, Word, text) and mentions a job.
metadata:
  version: "2.0.0"
  department: screening
---

# Screen Resumes

Turn a pile of CVs into a ranked, evidence-backed shortlist in minutes, and save every candidate to the CRM along the way.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md`, `connections.md`, `playbook/lessons/screen-resumes.md`, the **job brief**, and `playbook/lessons/client-<client-slug>.md`.
3. **Which job?**
   - If the user didn't say, and there's only one open job, use it.
   - If there are several, ask, listing the open jobs as options.
   - If the job has no brief yet, create one with `add-a-job` from the JD they have. Screening without a brief produces weak results.
4. **Which CVs?** Use whatever the user provided: uploaded files, a folder path, pasted text, a Google Drive or OneDrive folder, or "everyone who applied to X" from the ATS or inbox.

## Steps

**Big piles (about 50+ inbound applicants):** do a fast first pass on the knock-outs alone (location, right to work, required licence or registration, core skill clearly absent) and fully score only the people who pass or are `unknown`. Report the fast-pass numbers too. Most of a big inbound pile is clearly off-target, and full scorecards for those people waste time nobody reads.

### 1. Parse every CV
For each CV, extract into the candidates table format (`_system/data-model.md`):
- name, contact details, links, location
- current title and company
- dated work history
- skills
- certifications
- years of relevant experience, calculated from the dates
- stated salary, notice period and work authorization, **only if written in the CV**

Mark unreadable files and tell the user; don't guess their content.

**Duplicates:** match by email, LinkedIn URL, or name plus current company. If the person is already in the CRM, update the existing record and note "existing candidate" with their history.

### 2. Knock-out check
Use the brief's **Must-haves** and **Deal-breakers**. Each result is one of:
- `pass`
- `fail` (with the exact reason and CV evidence)
- `unknown` (not stated, so ask in screening)

`unknown` is **not** a fail. Never knock someone out for something the CV simply doesn't mention.

### 3. Score against the brief (0–100)
Use the scorecard in `references/scoring-rubric.md`:
- Weight must-haves, strong pluses, relevant experience depth, achievements and logistics fit.
- For every criterion, give **evidence**: a short quote or pointer, such as "Led migration to Kafka at Stripe, 2021–2023". Use "not found" if there's nothing.
- Apply the guardrails strictly: job-related criteria only, never protected characteristics, and ignore names, photos and graduation years as age signals.
- Apply any lessons, for example "for Acme, agency-side experience is a must-have".
- **Held down by unknowns:** if someone lands below Strong mainly because the CV doesn't mention a must-have (not because it shows they lack it), say so: "could be Strong: check Databricks on the call". CVs are short and people leave things out, so these are often the hidden good ones.
- **Worth verifying (flag, never reject):** dates that overlap or don't add up, a skills list with no role where those skills were used, or wording copied straight from the job ad. Note it as a question for the screening call. Many CVs are now written with AI tools, which isn't a reason to mark anyone down, but claims still need checking.

### 4. Rank and band
| Band | Score | Meaning |
|---|---|---|
| **Strong** | 75–100 | Recommend a call |
| **Possible** | 55–74 | Worth a look |
| **Unlikely** | below 55, or failed a knock-out | Not a fit for this role |

For each Strong and Possible candidate, write:
- **2 lines** on why they fit
- **the main gap or risk**
- **3 tailored screening questions**: one per unknown or gap, plus one about motivation

**Spot other jobs.** Check whether any Unlikely candidate looks strong for **another open job**. If so, flag it: "Not right for this, but a great fit for the Data Engineer role."

### 5. Save
- Add or update each person in the CRM's candidates table, and add a pipeline row for this job:
  - stage `Sourced` for new people
  - keep their current stage if they're further along
  - write the score into the pipeline row
- Write `jobs/<job-folder>/candidates/<name>.md` with the scorecard. Keep earlier scorecards; append, don't overwrite.
- Write the shortlist to `jobs/<job-folder>/shortlist-<date>.md` and, if the user would like it, a spreadsheet.
- Log one activity line per candidate in `activity-log.csv`.

For batches of 20 or more CVs, hand the parsing and scoring to the **screening-agent** in chunks of about 15. Merge the results and keep the ranking consistent by re-checking the top 10 together.

## Output to the user

```
Screened 42 CVs for Senior Backend Engineer (Acme)
✅ Strong (6) · 🤔 Possible (9) · ❌ Unlikely (27, of which 14 failed a knock-out)

1. Priya Raman — 88 — 7 yrs Java/Kafka, led payments platform at Stripe. Gap: no AWS mentioned.
2. ...
Also: 2 people look great for your Data Engineer role.
Full scorecards are saved. Anything you'd like me to look at differently?
```

## Human checkpoint and next step

The recruiter decides who moves forward. End with one ask that covers the decision and the next step, for example: "Who should I invite to a screening call: the top 6, or names? I can also send kind 'not this time' notes to the 27 who aren't a fit."
- A pick means: hand those people to `screening-call` (to book calls), or to `candidate-outreach` if they're sourced people who haven't been contacted yet.
- People the recruiter rejects: mark `Rejected` with the reason `agency: <short reason>`, and offer `candidate-updates` to send rejection notes after approval. Applicants who hear nothing are the agency's biggest reputation complaint.

## Feedback and learning

If the user disagrees with the ranking ("Priya should be lower, she job-hops"), follow `_system/learning-loop.md`:
- Ask what went wrong and what they'd have done instead.
- Save the rule (e.g. "penalize tenure under 12 months in 2+ consecutive roles, for this client") with the right scope.
- **Re-rank now** with the new rule.
