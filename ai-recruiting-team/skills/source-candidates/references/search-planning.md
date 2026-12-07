# Search Planning: from job brief to tool inputs

## 1. Read these parts of the brief

| Brief section | Use it for |
|---|---|
| Role title + "Target companies / titles" | title variations (3–6) |
| Must-haves | the 2–4 most distinctive skills, used as keywords. Skip generic ones like "communication" or "team player". |
| Location & work mode | locations (city + region, or country if remote) |
| Strong pluses | post-search scoring only. Don't put them in the search; it narrows it too much. |
| Deal-breakers | post-search filters (e.g. salary is unknown at search time; ask during screening) |
| Target companies | company employee search, `currentCompanies[]` |
| Client + its group companies | **always excluded** |

## 2. Title variations by example

- "Senior Backend Engineer (Java)" → Senior Backend Engineer, Senior Software Engineer, Senior Java Developer, Platform Engineer, Staff Engineer
- "Registered Nurse – ICU" → Registered Nurse, ICU Nurse, Critical Care Nurse, RN ICU
- "Financial Controller" → Financial Controller, Finance Manager, Assistant Controller, Head of Finance (smaller companies)
- "Warehouse Supervisor" → Warehouse Supervisor, Shift Supervisor, Operations Supervisor, Team Lead Warehouse

## 3. Inputs per source

### LinkedIn people search: `harvestapi/linkedin-profile-search`
```json
{
  "profileScraperMode": "Full",
  "searchQuery": "Java Kafka",
  "currentJobTitles": ["Senior Backend Engineer", "Senior Software Engineer", "Senior Java Developer"],
  "locations": ["Austin, Texas, United States"],
  "excludeCurrentCompanies": ["https://www.linkedin.com/company/<client>"],
  "maxItems": 60
}
```
- Keep the `searchQuery` to 1–3 skills. More than that returns almost nothing.
- Use `recentlyChangedJobs: true` only if the user wants people who are "possibly open" (recent movers). That's usually not useful for passive talent.
- For remote roles, search 2–3 big metro areas or the whole country, not "Remote".
- Seniority and years-of-experience IDs: check the actor's input schema for the current ID meanings before using them.

### Company employees: `harvestapi/linkedin-company-employees`
```json
{
  "profileScraperMode": "Full ($8 per 1k)",
  "companies": ["https://www.linkedin.com/company/stripe", "https://www.linkedin.com/company/ramp"],
  "jobTitles": ["Backend Engineer", "Software Engineer"],
  "locations": ["United States"],
  "maxItems": 60,
  "maxItemsPerCompany": 15
}
```
Remember the $0.02 start fee per company.

### GitHub: `automation-lab/github-scraper`
```json
{ "mode": "users", "searchQuery": "location:austin language:java", "sort": "followers", "maxResults": 40 }
```
GitHub profiles are thin. Use them for tech roles only, and score mainly on repos, languages and bio. Many have no email; that's expected.

### Google X-ray: `apify/google-search-scraper`
```
queries: site:linkedin.com/in "ICU nurse" "Phoenix"
         site:linkedin.com/in "critical care" "registered nurse" "Arizona"
maxPagesPerQuery: 2
```
Every paid add-on stays **off**. Send the best URLs to `harvestapi/linkedin-profile-scraper` for full details, within the approved budget.

### Apollo people search (connector)
Filters: `person_titles`, `person_locations`, `person_seniorities`, `organization_num_employees_ranges`, `q_keywords`. Request only the approved number. Reveal emails only for the shortlisted people.

### Clay (connector)
Use it for waterfall enrichment of the shortlisted people: email first, then phone if the agency wants calls. Respect the per-run credit cap.

## 4. Recommended source mix by niche

| Niche | Primary | Secondary | Contact data |
|---|---|---|---|
| Tech | LinkedIn search | GitHub, company employees | Apollo |
| Healthcare | LinkedIn search | Google X-ray (state + licence terms) | Clay or Apollo |
| Finance, sales, marketing | LinkedIn search | Company employees (competitors) | Apollo |
| Engineering, construction, trades, logistics | LinkedIn search | Google X-ray | Clay (phones matter) |
| Executive | Company employees (target companies) | LinkedIn search | Apollo + Clay |

## 5. Sizing

- **Target pool:** about 15 Strong candidates for one perm role; about 3× the headcount for volume or temp work.
- **Raw profiles needed:** (target − database Strong) × 4.
- **Recommend in steps:** start with 40–60 per source. If fewer than 25% come back Strong, broaden the titles or locations before buying more volume.

## 6. Handing results to scoring

Normalize each person to the candidates fields:
- From LinkedIn: build `experience[]` text as "Title — Company (start–end): description".
- `skills[]` → `skills`.
- `location.linkedinText` → `location`.

Pass them to the screening-agent with the brief. Keep the source URL on every record. It's needed for the privacy line in the first message.
