---
name: rediscover-candidates
description: >
  Searches the agency's own candidates first (CRM or ATS, office files, CV folders, job-board and ATS
  exports dropped into imports/, and the inbox) for people who fit a job, ranks them, and flags who
  is worth re-contacting, all before any paid sourcing. Finds silver medalists, "not now, try me later"
  people whose time has come, and contractors coming free. Use it whenever the user says "who in our
  database fits this", "search our database / ATS", "any past candidates for the [client] role", "find
  silver medalists", "who have we spoken to before for this", "here's my Naukri/Indeed/Bullhorn export",
  or asks to find candidates for a job: the database always goes first, because it's free.
metadata:
  version: "2.0.0"
  department: sourcing
---

# Rediscover Candidates

The agency's own database is the cheapest source and often the best one. These people already know the recruiter, and some nearly got hired last time. Most agencies under-use it because searching it by hand is tedious. Do that tedious part well, and be honest about how much is really there.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. Read `agency-profile.md` (`crm_mode`, `crm_name`), `connections.md`, `playbook/lessons/rediscover-candidates.md`, the job brief, and `playbook/lessons/client-<slug>.md` if it exists.
2. **Which job?** If the user didn't say and only one job is open, use it. Otherwise ask, with the open jobs as options. If the job has no brief, run `add-a-job` first (a rough brief is enough).

## 1. Build the search from the brief

Use the brief's *Search plan* if it has one: title variations, skills and synonyms, locations, target companies, exclusions. Search wide and then filter, because database records are messy:
- **Titles:** the variations plus near-titles a strong person might hold ("Platform Engineer" for a backend role, "Staff Nurse" and "Charge Nurse" for a Band 6 role).
- **Skills:** synonyms and spellings ("Postgres"/"PostgreSQL", "k8s"/"Kubernetes", "RGN"/"Registered Nurse").
- **Places:** nearby towns and both spellings ("Bengaluru"/"Bangalore"). Include remote-friendly people when the job allows remote.

Run the searches yourself. Never hand the user a search string.

## 2. Search every free source that exists

| crm_mode | How |
|---|---|
| `ats` | Use the connector's candidate search: several narrow searches beat one broad one. Also open **past jobs with similar titles** and pull everyone who reached Screened or further. If search is limited, pull recent candidates in batches and filter them yourself. |
| `airtable` / `sheets` | Query the candidates table on `current_title`, `skills`, `location`, `tags`. Join with pipeline to see past stages and outcomes. |
| `folder` | Read `candidates.csv` and `pipeline.csv`, and search the text of `candidates/*.md` and `jobs/*/candidates/*.md`. |

In every mode, also check whatever else exists:
- **`imports/`:** exports the user dropped in (Bullhorn, Naukri, Indeed, Reed, LinkedIn Recruiter, old spreadsheets). Read whatever columns they have. Add new people to the candidates table with `source` from the export (`database` for an ATS export, `other` plus `source_detail` such as "Naukri export 2026-12" for a job board). Match against existing records first by email, then LinkedIn URL, then name plus company, so nobody is duplicated. Tell the user how many were added and how many were already known.
- **CV files** in the office folder, or a Drive/OneDrive folder named in `connections.md`.
- **The inbox**, if connected: CVs and applications for similar roles in the last 12 months.
- **Contractors** (`contractors.csv` or table) with status `available` or `ending_soon`, for contract and temp jobs. Someone finishing an assignment next month is the easiest person in the world to place.

## 3. Sort out who shouldn't be approached

Set these aside and count them. Show the counts, so the user knows nothing was lost:
- `do_not_contact = yes` or `consent_status = withdrawn`: never contact.
- **Placed by this agency in the last 12 months**, or still in a guarantee: don't approach. Moving a recent placement damages the client relationship and can cost the fee.
- **Currently working at the client**: don't approach. Poaching from a client loses the client.
- **The agency's other clients' staff:** only if the brief or profile lists them as off-limits.
- **Already in this job's pipeline:** leave them where they are.
- **A known clash with a deal-breaker**, for example the record says they need visa sponsorship and the job offers none, or they want fully remote and the job is on-site. Keep them on a short "known clash" list with the reason. Circumstances change, and the recruiter may know more.

Flag these, but don't drop them. The recruiter decides:
- **In another live process** at Submitted or later ("also in process for the Globex role, final round on Friday").
- **Rejected before by the agency for a reason that isn't about skills** (for example "no-show twice"). Show the note; don't judge it yourself.

## 4. Rank

Score each match against the brief with the `screen-resumes` rubric (`skills/screen-resumes/references/scoring-rubric.md`) and its bands: **Strong** 75+, **Possible** 55–74, **Unlikely** below 55. With 20 or more people to score, hand batches of about 15 to the **screening-agent**.

Be honest about thin records. A CSV row or an export line can show title, skills and location, but almost never achievements or depth. Score these on the criteria the record can actually speak to (must-haves, pluses, logistics), scale the result to 100, and mark it "record only, CV not seen". Otherwise a perfect-fit person scores in the 50s just because a spreadsheet has no room for achievements. Missing information is `unknown`, never a negative.

Then add what only the database knows. This is often worth more than the score:
- **Silver medalists:** reached Submitted or Client Interview for a similar role and lost narrowly ("final round at Globex, March 2026, lost to an internal hire"). Put these at the top of their band.
- **"Not now" people whose time has come:** a note like "happy where I am, try me after my bonus in March" with the date now passed.
- **Last contact and how it ended:** warm, neutral, or "ghosted us".
- **Data age:** if the record or last contact is over 12 months old, mark it "check details before contacting". People move on.

## 5. Optional refresh (costs credits, so ask first)

If strong matches have stale or missing contact details, offer to refresh only those people: their LinkedIn profiles through Apify, or emails through Apollo or Clay. Follow `_system/credit-guard.md` (estimate, recommend, ask, cap, log). Never refresh anyone below Possible.

## 6. Save

- Add each Strong and Possible match to this job's pipeline: stage `Sourced`, their `score`, and `next_action` "re-engage" with a reason ("silver medalist, Globex final round"). Keep their existing candidate record; never create duplicates.
- Append a short scorecard under this job in their candidate notes file.
- Write `jobs/<job-folder>/rediscovery-<date>.md` with the ranked list, everything set aside and why, and the sources searched. Add one line to `activity-log.csv` with the counts.
- Update the brief's *Search plan* with the date it was last run.

## 7. Show the result and ask one question

Keep it short. Lead with the best people and why they're warm, then the honest verdict on whether it's enough. For example:

```
Searched your database for Senior Backend Engineer (Acme): 412 records, plus your Naukri export
(38 new people added). Free, no credits used.

9 worth contacting: ✅ 4 Strong · 🤔 5 Possible
1. Priya Raman (86): final round with you for a similar role at Globex in March; lost to an
   internal hire. Last spoke 8 months ago, warm.
2. Dev Patel (81): said "try me after my bonus in March". It's now December.
...
Set aside: 2 placed by you this year · 1 works at Acme · 3 asked not to be contacted.
Flagged: Sam Okoro is in final round for the Globex job on Friday.

9 is a decent start, but most searches need 15–20 people approached to get a strong shortlist.
Who should I reach out to: all 9, the top 4, or names? Then I can look outside for more
(I'll show you the cost first).
```

If the database has almost nothing for this job, say so plainly in one line and offer the fastest way forward. That might be dropping in an export (Naukri, Indeed, Bullhorn), outside search through Apify if it's connected, or a job ad for nursing, care and trades. Don't pad a weak list to make it look bigger.

Replies like "all", "top 4" or a list of names mean: go ahead and hand over to `candidate-outreach`. Re-engagement messages should mention the last conversation ("we spoke in March about the Globex role…"), and they need the privacy notice if the person has never been contacted under the current rules (`_system/guardrails.md`). If the user wants more people, hand over to `source-candidates`.

## Feedback

After the user picks, a single 👍/👎 is enough. If they correct the list ("never include people we rejected for attitude", "Acme won't take anyone from Globex"), follow `_system/learning-loop.md`: save the rule to this skill's lessons or the client's, re-filter, and show the corrected list.
