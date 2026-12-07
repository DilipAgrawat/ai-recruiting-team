# Apify Actor Guide: which scraper to use, what it costs, how to cap it

Use this for every Apify run. It covers candidate sourcing, job data, salary benchmarks and contractor redeployment. Always follow `credit-guard.md` first.

Prices below are Apify's **free-tier** list prices, reviewed December 2026. Paid plans are usually cheaper. Before quoting a cost, check the actor's current price with the actor details tool if you can; prices change. All the picks are **pay-per-event**: the event price already includes platform usage, so it isn't charged twice. **None of them use the user's LinkedIn login or cookies.**

## How to run any actor safely

1. Read the actor's details or input schema if you haven't in this session. Field names can change.
2. Set the actor's **own result cap** (the "Cap field" column below).
3. Set the run's **`maxTotalChargeUsd`** (in the call options) to the approved budget for this run. Apify stops the actor at that amount and never charges above it.
4. Set a **timeout** of 600–1800 seconds and a modest **memory**, for example 1024–2048 MB. Lower memory means lower start fees.
5. For long runs, start without waiting, then check the run status. Don't block for minutes.
6. Afterwards, read the run's actual cost (`usageTotalUsd` on the run) and log it.

**Reading the balance:** the account's monthly limit and usage come from `https://api.apify.com/v2/users/me/limits`.
- Remaining = `limits.maxMonthlyUsageUsd` − `current.monthlyUsageUsd`.
- The billing cycle is `monthlyUsageCycle.startAt/endAt`.
- With the Apify connector, read this URL as a resource, or use the connector's account/usage tools. If neither is available, say you can't see the live balance and rely on `credits-log.csv`.

## Candidate sourcing

### LinkedIn people search: `harvestapi/linkedin-profile-search`
Searches by title, location, company and keywords. **No cookies.** 62k users, rating 4.4.

| Setting | Value |
|---|---|
| Mode field | `profileScraperMode`: `"Short"` (cheapest, basic fields) · `"Full"` (experience + skills, **recommended for scoring**) · `"Full + email search"` |
| Search | `searchQuery`: keywords and skills; LinkedIn boolean operators work |
| Filters | `currentJobTitles[]`, `pastJobTitles[]`, `locations[]`, `currentCompanies[]` (LinkedIn company URLs), `pastCompanies[]`, `yearsOfExperienceIds[]`, `seniorityLevelIds[]`, `recentlyChangedJobs`; exclude versions such as `excludeCurrentCompanies[]` |
| **Cap field** | **`maxItems`** (25 profiles per page) |
| Cost | $0.10 per search page of 25, **plus** $0.004 per profile (Full) or $0.01 (Full + email) |
| Rule of thumb | 100 profiles: about **$0.80 in Full mode**, about **$1.40 with email search** |

Notes:
- Write locations in full: "United Kingdom", not "UK" (which resolves to Ukraine). Prefer city plus region or country.
- There's **no skills filter**. Put the key skills in `searchQuery` and filter afterwards on the `skills[]` output.
- Output fields:
  - identity: `linkedinUrl`, `firstName`, `lastName`, `headline`, `about`, `openToWork`
  - `location.linkedinText`, `location.parsed`
  - `currentPosition[].companyName`
  - `experience[]` (`position`, `companyName`, `startDate`, `endDate`, `description`, `skills`)
  - `education[]`, `skills[]`, `certifications[]`, `languages[]`
- The email field name in the output isn't documented. Check the first result for any email-like field (for example `emails`), and record what you find in `connections.md` for next time.
- Alternative: `memo23/linkedin-people-search`, about $0.006 per profile. Leave its `cookie` field empty.

### LinkedIn profile details by URL: `harvestapi/linkedin-profile-scraper`
Enriches a list of profile URLs you already have. **No cookies.** 108k users, rating 4.6.
- `profileScraperMode` takes the exact strings `"Profile details no email ($4 per 1k)"` or `"Profile details + email search ($10 per 1k)"`.
- Targets go in `urls[]` (or `queries[]` / `publicIdentifiers[]`).
- **Cap:** there's no count field. The cost equals the number of URLs, so cap the list you send.
- Cost: $0.004 per profile, or $0.01 per profile with email.

### Employees of specific companies: `harvestapi/linkedin-company-employees`
Use it to "find senior engineers at these 10 target companies".
- `companies[]` (LinkedIn company URLs), `jobTitles[]`, `locations[]`, `searchQuery`, `seniorityLevelIds[]`.
- **Caps:** `maxItems`, plus `maxItemsPerCompany`.
- `profileScraperMode`: `"Short ($4 per 1k)"`, `"Full ($8 per 1k)"` or `"Full + email search ($12 per 1k)"`.
- Cost: plus **$0.02 start fee per company** in one-by-one mode.
- Simpler alternative: the people search above with `currentCompanies[]`.

### GitHub developers (tech roles): `automation-lab/github-scraper`
- `mode: "users"`, with `searchQuery` using GitHub qualifiers such as `location:austin language:java`. Also `location`, `language`, `minFollowers`, `sort`.
- **Cap:** **`maxResults`**.
- Cost: about $0.0007 per profile plus a $0.002 run fee, so 100 developers cost about $0.08.
- Output: `username`, `name`, `bio`, `company`, `location`, `email` (public only), `blog`, `followers`, `publicRepos`, `url`.
- This actor is small (about 100 users). If it fails, try `dami_studio/github-scraper` (cap: `maxItems`), then tell the user.

### Google X-ray (backup for niche searches): `apify/google-search-scraper`
- `queries`: one per line, e.g. `site:linkedin.com/in "registered nurse" "Phoenix"`.
- **Cap:** **`maxPagesPerQuery`** (about 10 results per page).
- Cost: about $0.0045 per results page.
- **Keep every paid add-on off**, including AI-mode and leads enrichment; they cost $0.10–$0.20 each.
- Returns only links and snippets. Enrich the best ones with the profile scraper.

### Indeed candidates
**Not available.** Indeed's résumé search needs a paid employer login. Use Indeed for **job data** only. If a user asks for Indeed candidates, explain this in one line. If the agency has its own Indeed CV search, ask them to download the CVs they find into `imports/`, and search those for free. Otherwise offer LinkedIn or Apollo.

## Job data (salary benchmarks, matching people to live roles, redeployment)

| Source | Actor | Key inputs | **Cap field** | Cost |
|---|---|---|---|---|
| LinkedIn Jobs | `curious_coder/linkedin-jobs-scraper` | `keywords`, `location`, `datePosted` (`pastWeek` etc.), `companyIds[]`; set `scrapeCompany: false` unless company data is needed | **`limitPerSource`** | about $0.002 per job; 100 jobs ≈ $0.20 |
| Indeed | `valig/indeed-jobs-scraper` | `country` (ISO, e.g. `us`), `title`, `location`, `datePosted` (`1/3/7/14`) | **`limit`** | about $0.0001 per job + $0.001 start; 200 jobs ≈ $0.03 |
| Glassdoor (+ salary benchmarks) | `bebity/glassdoor-jobs-scraper` | `keyword`, `location`, `postedWithinDays`, `salaryBenchmark: true` for pay ranges | **`maxItems`** | $0.0004 per job, + $0.001 per salary benchmark found |

Useful outputs:
- LinkedIn Jobs: `title`, `companyName`, `location`, `salaryInfo`, `postedAt`, `applicantsCount`, `descriptionText`, `jobPosterName`, `jobPosterTitle`, `link`.
- Indeed: `title`, `employer.name`, `location.city`, `baseSalary.min/max/unitOfWork/currencyCode`, `description.text`.
- Glassdoor: `job_title`, `job_salary` (min/median/max), `job_salary_benchmark` (p10–p90 for base and total pay).

Alternatives: `valig/linkedin-jobs-scraper` (cap `limit`), `borderline/indeed-scraper` (cap `maxRows`), `valig/glassdoor-jobs-scraper` (cap `limit`).

## Quick estimates for the credit guard

| Task | Typical request | Approx. cost (free tier) |
|---|---|---|
| Source a role on LinkedIn (Full) | 60 profiles | about $0.50 |
| Same, with email search | 60 profiles | about $0.85 |
| Tech role: LinkedIn 60 + GitHub 50 | — | about $0.55 |
| Salary benchmark | 50 Glassdoor jobs with benchmark + 50 LinkedIn jobs | about $0.20 |
| Live jobs for redeployment / matching | 200 Indeed + 100 LinkedIn jobs | about $0.25 |

Add about 20% margin to estimates and set `maxTotalChargeUsd` to the approved amount. If the live price from the actor details is higher than this table, use the live price and tell the user.

## If an actor fails or changes
1. Read the error and the actor's current input schema. Fix the input, for example a renamed field, and retry once.
2. If it still fails, switch to the listed alternative, which needs the same approval. If the alternative costs more, re-confirm the cost.
3. If nothing works, tell the user plainly and fall back to free sources: their database, Apollo if connected, or web search.
4. Note what worked in `connections.md` so the next run starts with it.
