---
name: source-candidates
description: >
  Finds new candidates for a job automatically: plans the search from the job brief, runs it through
  the user's connected Apify (LinkedIn, GitHub), Apollo and Clay accounts after showing the cost and
  getting a yes, removes duplicates, finds emails for the best people only, scores everyone and saves
  a ranked longlist to the CRM. The user never runs a search by hand. Use it whenever the user says
  "find candidates", "source [role]s in [city]", "find me 40 senior Java developers", "search
  LinkedIn", "build a longlist", "find people at [company]", "get more candidates", or when the
  agency's own database didn't have enough matches.
metadata:
  version: "2.0.0"
  department: sourcing
---

# Source Candidates

Find new people for a job **automatically**. You plan the search, run the scrapers and data tools, remove duplicates, enrich, score and save. The user does two things: approves the cost and picks who to contact.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`: `candidate_sources`, `budgets`, `countries`
   - `connections.md`
   - `playbook/lessons/source-candidates.md`
   - the **job brief**, including its "Search plan" section
   - `playbook/lessons/client-<client-slug>.md`
   - `_system/credit-guard.md` and `_system/apify-actors.md`
3. **Which job?** Ask only if it's unclear. If there's no brief, run `add-a-job` first. Searching without a brief wastes credits.
4. **Database first.** If `rediscover-candidates` hasn't run for this job in the last 7 days, run it first (it's free). Keep its matches. The paid search only needs to fill the gap.
5. **Reuse recent runs.** If a paid run with the same job and filters happened less than 14 days ago (check the brief's Search plan and `credits-log.csv`), reuse its saved results. Don't pay twice. Offer a fresh run only if the user asks.
6. **Which sources?** Use `candidate_sources` from the profile. Ask only if it's empty, with options recommended for the niche (see `references/search-planning.md`). Indeed has **no candidate search**; it's job data only. If the user asks for Indeed candidates, say so in one line and offer LinkedIn or Apollo instead.
7. **Tools connected?** Check that each chosen tool responds. If Apify, Apollo or Clay isn't connected, say: "To search LinkedIn for you I need Apify connected. It takes about 3 minutes. Want the steps?" Then use `connect-my-tools`. Meanwhile, run whatever sources are connected. If nothing paid is connected, offer the free route too: export results from their own LinkedIn Recruiter, Naukri, Indeed or Reed account into `imports/`, and `rediscover-candidates` will screen them.
8. **Does outside search suit this role?** Nurses, carers, warehouse and many trades workers rarely keep LinkedIn profiles current. For those roles, say so in one line, keep the LinkedIn search small, and suggest the agency's own job ad and database as the main route.

## Steps

### 1. Plan the search (silently)
Turn the brief into concrete actor and tool inputs using `references/search-planning.md`:
- title variations
- the 2–4 most distinctive must-have skills as keywords
- locations written in full
- seniority and years of experience
- target and excluded companies (**always exclude the client itself**)

Split very broad searches into narrower ones, for example by city or by title. Never show raw search strings to the user.

**How many to aim for:** use the volume in the brief's Search plan if it has one (most perm roles need 60–100 sourced profiles per hire). Otherwise: the gap between about 15 strong people and what the database already gave, multiplied by about 4, since only about 1 in 4 raw profiles ends up a good fit. Take off anyone the database already gave, then recommend the lower end of that number for the first run. If the user gives a number ("find me 30 nurses"), read it as people they want to see on the list, not raw profiles to scrape. Say what that means for the search size in one line. A second run is cheap to approve if the first one is thin, and an over-sized first run wastes money on people nobody contacts.

### 2. Credit check (mandatory)
Follow `_system/credit-guard.md` exactly:
1. Read the budgets, this month's spend from `credits-log.csv`, and the live Apify balance or Apollo credits where available.
2. Estimate the cost per source using `_system/apify-actors.md`, checked against the live actor price where you can.
3. Recommend the smaller sensible number and ask. For example:

> To fill the gap I'd search **LinkedIn for 60 profiles** (full details) and **GitHub for 40 developers**, then find emails for the best 25 with Apollo.
> Estimated cost: **about $0.60 on Apify** + **25 Apollo credits**.
> This month: $11.20 of $30 Apify used · 310 of 1,000 Apollo credits used.
> **Go with this, go bigger (100 + 60), or your own numbers?**

Don't run anything until the user says yes. If `playbook/lessons/credit-guard.md` contains a standing approval and the run is under it, go ahead, but still report the cost.

### 3. Run the searches
Run each approved source. Where possible, start them in parallel without waiting, then check on them.

| Source | Tool | Notes |
|---|---|---|
| LinkedIn by title, location and skills | Apify `harvestapi/linkedin-profile-search`, mode `"Full"` | `maxItems` = the approved count. Exclude the client. Location in full. |
| People at specific companies | Apify `harvestapi/linkedin-company-employees` | Use when the brief has target companies. `maxItems` + `maxItemsPerCompany`. |
| Tech roles | Apify `automation-lab/github-scraper`, `mode: "users"` | Location and language qualifiers. Cap is `maxResults`. |
| Niche roles / backup | Apify `apify/google-search-scraper` (X-ray) | All paid add-ons off. Cap is `maxPagesPerQuery`. Enrich the best links afterwards. |
| People database | Apollo people search (connector) | Title, location, seniority filters. Only request the approved number. |
| Waterfall enrichment | Clay (connector) | Use when Clay is the chosen enrichment tool. |

**Every Apify run gets:**
- the actor's own cap field
- call option `maxTotalChargeUsd` = the approved amount for that source
- a timeout of 600–1800 seconds
- memory of 1024–2048 MB

Runs often take a few minutes. Start them, tell the user in one line that they're running ("Searching LinkedIn now, usually 2–5 minutes"), then check their status until they finish rather than waiting on one long call. For large jobs, hand the runs and the merging to the **sourcing-agent**.

If an actor fails, follow the "If an actor fails" steps in `_system/apify-actors.md`. If the fallback costs more, ask again.

### 4. Clean, merge and remove duplicates
1. Normalize each result into the candidates table format (`_system/data-model.md`):
   - name, headline, current title and company, location, LinkedIn or GitHub URL
   - skills
   - years of experience, calculated from the experience dates
   - source and source detail (e.g. "linkedin search 2026-12-06")
2. **Remove duplicates** across sources: by LinkedIn URL, email, GitHub URL, or name plus current company.
3. **Remove duplicates against the CRM.** Anyone already there: update their record, don't create a new one, and don't pay to enrich them again.
4. Drop and count these people:
   - `do_not_contact`
   - working at the client
   - placed by the agency less than 12 months ago
   - clearly outside the location or work mode (wrong country, unless the role is remote)

### 5. Score
Hand the merged list to `screen-resumes` scoring. For 20 or more people, use the **screening-agent** in batches of about 15.
- A profile is less complete than a CV. Treat anything not stated as `unknown`, not as a fail.
- Band the results Strong, Possible or Unlikely.
- For each Strong and Possible person, write one line of evidence from the profile: what they've actually done that matches a must-have, and anything that makes them easier to move (a long tenure ending, a recent acquisition or layoffs at their company, "open to work"). That line is what makes a longlist useful; a bare score isn't.

### 6. Enrich contact details (only the people worth contacting)
- Only **Strong** and the best **Possible** candidates without an email, up to the approved number. Use Apollo or Clay, or the "+ email" mode of the Apify profile scraper if the user chose that.
- Never enrich Unlikely candidates.
- Record found emails. Mark people without one "LinkedIn only".

### 7. Report and log the cost
1. Read each run's actual cost: `usageTotalUsd` on the Apify run, and the credits Apollo or Clay report.
2. Tell the user, e.g. "Used $0.54 on Apify and 22 Apollo credits. This month: $11.74 of $30."
3. Append a line to `credits-log.csv` for each tool.
4. Update the brief's **Search plan** with the date, sources, filters and counts, so the run can be reused within 14 days.

## Save

- **Candidates** (per `crm_mode`): create the new people, update existing ones.
  - `source` = linkedin, github, apollo, clay or other
  - `privacy_notice_sent = no`
  - `consent_status = none`
- **Pipeline:** one row per person at stage `Sourced`, with their score. `next_action` is "contact" for Strong and Possible.
- **Files:**
  - `jobs/<job-folder>/candidates/<name>.md` for Strong and Possible people, with their profile summary and scorecard
  - `jobs/<job-folder>/longlist-<date>.md` with the full ranked list
- **activity-log.csv:** one line per run and one per person added.

## Output to the user

```
Sourced Senior Backend Engineer (Acme): 96 profiles found → 71 new (25 were already in your database)
Removed: 4 at Acme · 2 placed by you this year · 1 do-not-contact
✅ Strong (11) · 🤔 Possible (17) · ❌ Unlikely (43)
1. Marco Diaz — 84 — 6 yrs Java + Kafka at a payments startup, Austin. Email found.
2. ...
Plus 9 from your database → 20 Strong in total.
Cost: $0.54 Apify + 22 Apollo credits (logged).

Who should I write to: all 20 Strong, the top 15, or names? I'll draft personal
messages and you approve them in one batch before anything goes out.
```

End with that one ask: the recruiter picks who to contact (a human decision), and a pick means hand over to `candidate-outreach`. If the results are thin, say why (too narrow a location, a rare skill) and suggest the one change most likely to help, with its cost.

## Feedback and learning

If the user says the people are wrong ("too junior", "should be from agencies, not product companies"), follow `_system/learning-loop.md`. Ask what was wrong and what they'd have done instead, then:
1. Save the rule, scoped to the job or client.
2. Re-score the existing longlist for free.
3. Offer a corrected search only if needed. That needs a new credit check.
