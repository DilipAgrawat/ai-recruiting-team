---
name: referrals-and-talent-pool
description: >
  Keeps the agency's network working: asks placed candidates for specific referrals, sends check-ins
  to "not now" candidates when they're due, matches the database to newly opened jobs, and (with
  Apify job data) shows where the agency's best available candidates are in demand and what the
  market pays. Use it whenever the user says "ask for referrals", "who do our placed candidates
  know", "keep the talent pool warm", "nurture", "job alerts", "match our candidates to open jobs",
  "check in with the not-now people", "talent pool sweep", or "find live jobs for our candidates".
metadata:
  version: "2.0.0"
  department: sourcing
---

# Referrals and Talent Pool

Keep the agency's network working for it. There are four jobs here: **referral asks**, **nurture check-ins**, **job alerts** (matching people to the agency's own open jobs), and **live market matching** (seeing which real job ads fit strong candidates). Run whichever the user asks for. A "talent pool sweep" means parts 1–3, which are all free, then the summary. Part 4 runs only when asked and when Apify is connected.

**One message per person per sweep.** If someone qualifies for several parts, send the most useful one: a pitch for a live job, then a check-in, then a referral ask. "Strong" and "Possible" mean the `screen-resumes` bands (75+ and 55–74).

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`: `tone`, `approval_style`, `job_data_sources`, `budgets`, `business_model`
   - `connections.md`
   - `playbook/lessons/referrals-and-talent-pool.md`
   - the open jobs and their briefs
   - `_system/writing-style.md`, `_system/guardrails.md`
3. Always exclude anyone with `do_not_contact` or `consent_status = withdrawn`. Never message anyone more than once in 30 days through this skill.

## 1. Referral asks

**Who to ask:**
- Candidates placed 30–365 days ago who are doing well, according to the placement notes or aftercare check-ins.
- Strong candidates who said "not now" but were friendly.
- Anyone who replied with a referral before.

Skip anyone placed in the last 30 days, anyone with an open issue in aftercare, and anyone asked for a referral in the last 90 days by this skill or `reviews-and-account-growth` (check `activity-log.csv`).

**What to ask for:** be specific. Name 1–2 current open roles in one line each: "Do you know a senior backend engineer who'd like a hybrid role in Austin?" Specific asks get far more names than "know anyone looking?".

- Mention the referral reward only if the profile or lessons say the agency offers one.
- Keep it to 40–70 words, personal, and mention how they're doing in their own role.
- **Checkpoint:** show the batch and get "send all / edit / skip". Then send.
- **When a name comes back:** create the person with `source = referral` and `source_detail` = the referrer's name and candidate ID. Thank the referrer. Then offer to source and contact the referred person (`candidate-outreach`, which mentions the referrer only if the referrer agreed).

## 2. Nurture check-ins

Find candidates whose `next_action` is "nurture" and whose `next_action_due` has arrived, plus Strong candidates with no contact for 6 months or more.

- Write a short, genuinely useful check-in (25–60 words). Pick one:
  - a relevant open role
  - a market note (e.g. "salaries for senior data engineers in Austin are up about 8% this year", only if you have real data from step 4)
  - a simple "still happy at Stripe?"
- With `exceptions_only`: nurture check-ins with no specific job pitch can go automatically. Anything pitching a specific role needs approval.
- Sort the replies like `candidate-outreach` step 6 does. Interested people move to `Interested` for the matching job.
- Set the next nurture date: 3–6 months, or whatever they asked for.

## 3. Job alerts: match the database to open jobs

For each open job, especially new ones:
1. Run the `rediscover-candidates` matching logic against the whole database. It's free.
2. Exclude people placed less than 12 months ago, people employed at the client, and people contacted in the last 30 days. People already in that job's pipeline aren't new matches. If they're still at `Sourced` and haven't been contacted, mention them in one line ("Elena and Nina are lined up from Tuesday's search, not yet contacted") rather than dropping them silently.
3. Score them (`screen-resumes` rubric; screening-agent for 20 or more) and keep Strong and Possible.
4. **Output per job:** "4 people in your database fit the new Data Engineer role. Want me to message them?" This hands over to `candidate-outreach`, re-engagement style.

## 4. Live market matching (uses Apify credits)

Use live job ads from `job_data_sources` (LinkedIn Jobs, Indeed, Glassdoor) for three things:
- **Spotting demand for strong candidates.** Find which companies are hiring for profiles like your best available candidates. That's a cue to present them (the founder's BD call), or a hint about which skills are hot.
- **Salary context** for nurture messages and for the recruiter.
- **Redeployment of contractors** whose assignments end soon (shared with `fill-shifts`).

**Steps:**
1. Group the candidates to match by role and location. For example "3 senior backend engineers, Austin" becomes one search, not three.
2. **Credit check** (`_system/credit-guard.md`): estimate the cost using `_system/apify-actors.md`. Job data is cheap: about $0.20 per 100 LinkedIn jobs and about $0.03 per 200 Indeed jobs. Recommend 50–100 jobs per role group, ask, and cap the run with the actor's limit field plus `maxTotalChargeUsd`.
3. Run the approved actors:
   - `curious_coder/linkedin-jobs-scraper`: `keywords`, `location`, `datePosted: "pastWeek"`, `limitPerSource`, `scrapeCompany: false`
   - `valig/indeed-jobs-scraper`: `country`, `title`, `location`, `datePosted: "7"`, `limit`
   - `bebity/glassdoor-jobs-scraper`: `keyword`, `location`, `maxItems`, `salaryBenchmark: true`, when salary data is wanted
4. Remove duplicate jobs across boards (same company plus same title). **Exclude jobs posted by other agencies** where you can tell, and the agency's own clients' roles that are already in `jobs`.
5. Match each candidate to the top 3–5 live jobs by skills, seniority and location. Write the reason in one line.
6. Report the actual cost and log it to `credits-log.csv`.

**Output:**
```
Live market check (82 jobs scraped from LinkedIn + Indeed, cost $0.19)
Priya Raman (Strong, available): 5 matching openings: Ramp (Sr Backend, $180–200k), Brex, …
Hot skills this week in Austin backend ads: Kafka (41%), Go (33%), AWS (60%)
Median advertised salary, Senior Backend, Austin: $172k (from 38 ads with salary)
```

**Boundary:** this skill never contacts the hiring companies. That's business development, which this plugin doesn't do. Present the findings and let the founder decide. Never send a candidate's details anywhere without consent (`_system/guardrails.md`).

## Save

- Record new referrals and updated nurture dates in the CRM (`next_action`, `next_action_due`, `last_contact`).
- Write the sweep summary to `reports/talent-pool-<date>.md`, including market data with its source and date.
- Add one `activity-log.csv` line per message and per match list. Log every paid run to `credits-log.csv`.

## Human checkpoint and the one ask

- Referral asks and job-pitch messages: approve the batch.
- Any idea to approach a hiring company: the founder's call. Just present the facts.
- Paid market runs: the credit guard.

End the sweep with one ask that combines the batch approval and the next step, for example: "6 referral asks and 4 check-ins are ready below. Send all, edit some, or skip? I can also run this sweep every Monday with your briefing." Set up a scheduled task only if the app supports it. Otherwise suggest saying "talent pool sweep" weekly.

If the user corrects something ("only ask people placed 6+ months ago", "skip Glassdoor, its salaries are off for our niche"), follow `_system/learning-loop.md` and apply the rule from the next sweep.
