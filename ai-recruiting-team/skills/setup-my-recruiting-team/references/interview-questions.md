# Setup questions, country defaults and recommendations

## Contents
1. Core questions (day one)
2. Optional: business terms
3. Country defaults
4. "Still to learn": what to ask later, and when
5. Where data lives (CRM recommendation)
6. Candidate and job-data sources

---

## 1. Core questions (day one)

Skip any question the user has already answered. Multiple choice where it helps; free text is always fine.

| # | Question | Options / notes | Profile keys |
|---|---|---|---|
| 1 | What's your agency called, and what's your name and role? | If they aren't the owner, ask the owner's name in the same breath. | agency_name, user_name, user_role, owner_name |
| 2 | Which country and city are you in? (Where are most of your clients?) | Free text. Ask for a timezone only if the country has several (US, CA, AU) and the city doesn't settle it. | countries, cities, currency, timezone |
| 3 | What do you recruit for? | Tech · Healthcare/nursing · Finance & accounting · Sales & marketing · Engineering & manufacturing · Construction & trades · Logistics & warehouse · Executive search · Generalist. Then "top 3–5 roles?" and **Perm · Contract/temp · Both** | niche, roles_placed, business_model |
| 4 | Where do your candidates live today? | An ATS (which?) · Spreadsheets · Job-board exports (Naukri, Indeed, Reed…) · Notion/other · Nowhere yet | existing_data, crm_target (see section 5) |
| 5 | Which of these do you already have? (tick any) | Gmail · Outlook/Microsoft 365 · Apify · Apollo · Clay · LinkedIn Recruiter · a job-board CV database (Naukri, Indeed, Reed…). Calendar follows email unless they say otherwise. If they have no Apify, mention it in one line as the tool that finds new candidates automatically (it needs a paid Apify plan; `connect-my-tools` explains it), and move on. No hard sell. | email_tool, calendar_tool, candidate_sources, existing_data |
| 6 | How should messages sound? | Warm & direct (default) · Formal · Casual. The sign-off is built from their name and agency and confirmed in the summary. A style sample is asked for at the first outreach. | tone, sign_off |

Defaults for anything not asked:
- `approval_style: every_batch`. They see each batch before it's sent. Mention once that routine reminders can go automatically later if they want.
- `submission_format: anonymized_template`.
- `job_data_sources`: LinkedIn Jobs + Indeed (+ Glassdoor in US/UK).
- `candidate_sources`: database first, then the recommendations in section 6.

## 2. Optional: business terms

Only if the user says yes to "give me your fees and terms now", or volunteers them. Prefill each question with the country default ("UK agencies usually charge 18%, is that you?") so a one-word answer works.

**Perm** (if they do perm):
- Usual fee %, and what it's calculated on (first-year base, annual CTC, total package)
- Guarantee type: free replacement · sliding rebate (ask the schedule) · refund · none. Then the length.
- When they invoice (start date / offer acceptance) and the payment terms

**Contract/temp** (if they do it):
- Do they quote a **margin** (an amount over the pay rate, such as £5/hr, or a % of the charge rate) or a **markup** (a % added to the pay rate)? A 50% markup is a 33% margin, so don't mix them up.
- How contractors are engaged (US W-2 / 1099 / C2C · UK PAYE / umbrella / Ltd · India payroll / third party). This changes what a rate means, so ask it at the first booking if it isn't given.
- Timesheet frequency, invoicing frequency, payment terms
- Compliance checks they must track (healthcare: DBS, professional registration/NMC PIN, right to work, mandatory training, occupational health)

**People** (only if they have recruiters other than the owner): how commission works (none, % of fee, threshold such as 3× base, tiers).

## 3. Country defaults

Use these whenever the user hasn't given a value. Mark each one `# default`, and always show the defaults in the confirmation summary so they can correct them. They're typical figures, not rules.

| Country | Currency | Perm fee | Guarantee | Payment terms | Invoice on | Main job boards / CV databases |
|---|---|---|---|---|---|---|
| United States | USD | 20% of first-year base | 90-day free replacement | Net 30 | start date | LinkedIn, Indeed, Dice (tech), ZipRecruiter |
| United Kingdom | GBP | 18% of first-year base | 12-week sliding rebate (e.g. 100/50/25%) | 30 days | start date | LinkedIn, Indeed, Reed, CV-Library, Totaljobs, NHS Jobs (health) |
| India | INR | 8.33% of annual CTC (one month) | 90-day free replacement | 30 days | start (joining) date | Naukri, LinkedIn, Indeed, Foundit |
| Ireland / EU | EUR | 18–20% | 3-month sliding rebate | 30 days | start date | LinkedIn, Indeed, StepStone (DACH), local boards |
| Australia | AUD | 15–20% (loosely sourced) | 3-month replacement | 14–30 days | start date | Seek, LinkedIn, Indeed |
| Canada | CAD | 18–20% (loosely sourced) | 90-day replacement | 30 days | start date | LinkedIn, Indeed, Workopolis |
| Other | local | 18–20% | 90 days | 30 days | start date | LinkedIn, Indeed, the main local board |

Temp/contract defaults: a UK margin of about 20–30% of the charge rate, a US markup of 30–60%. Always mark them `# TODO` rather than guessing a number for invoices.

Legal note per country: see `system/guardrails.md` section 2.

## 4. "Still to learn": what to ask later, and when

Write the rows that apply into the profile's "Still to learn" table. The skill named in each row asks the question at that moment, in one line, with the default prefilled.

| What | Ask when | Asked by |
|---|---|---|
| Perm fee %, fee basis | Before the first offer, submission terms or invoice | offer-and-close, invoicing-and-collections |
| Guarantee type and schedule | First placement | invoicing-and-collections, placement-aftercare |
| Payment terms, invoice trigger | First invoice | invoicing-and-collections |
| Margin vs markup, rates | First contract booking or timesheet | fill-shifts, timesheets |
| Commission rules | First commission report | commissions-and-forecast |
| Credit budgets (Apify / Apollo / Clay) | First paid run | credit guard (every paid skill) |
| Job-data sources | First salary check or market scan | add-a-job, referrals-and-talent-pool |
| Submission format, CV template | First submission | submit-candidate |
| Auto-send for routine messages | After the first 2–3 approved batches ("Want reminders like these to go without asking?") | candidate-updates, timesheets |
| Calendar link, working hours | First interview booking | schedule-interviews |
| A sample message in their own words | First outreach batch | candidate-outreach |
| Team members and who owns which jobs | First time work is assigned or reported per person | add-a-job, recruiting-dashboard |

## 5. Where data lives (CRM recommendation)

| They use | Recommend | Set |
|---|---|---|
| Recruit CRM, Loxo, Manatal, Zoho Recruit, Recruiterflow, Crelate | Connect it. It has an official Claude connector. (Some need an admin to switch on access first. `connect-my-tools` covers that.) | crm_target: ats, crm_name |
| **Bullhorn** | **An Airtable working copy**, refreshed with a CSV export from Bullhorn, with updates going back by CSV import. One sentence of why: Bullhorn's API policy doesn't allow AI tools without Bullhorn's written permission. Offer a direct connector only if they already have that permission in writing. | crm_target: airtable, existing_data: Bullhorn |
| JobAdder, Vincere, others without an official connector | A third-party connector if they're comfortable with one, or an Airtable working copy. One sentence on the trade-off: a connector is live but third-party, and a working copy is safe but needs a weekly export. | crm_target: ats or airtable |
| Spreadsheets, Notion, nothing | **Airtable** (recommended: built for them and easy to filter), or **Google Sheets** if they live in Google. Offer to import their existing sheet. | crm_target: airtable / sheets |
| Job-board exports only (Naukri, Indeed, Reed…) | Same as spreadsheets. Their exports become the starting database. | crm_target: airtable / sheets, existing_data |
| "Don't want to connect anything" | The office folder (CSVs that open in Excel) | crm_target: folder |

`crm_mode` stays `folder` until the target is connected and built (`system/crm-builder.md`).

## 6. Candidate and job-data sources

Always search the agency's own data first (database, exports, past applicants). It's free and often holds the best people.

| Niche | Automated candidate sources after the database | Notes |
|---|---|---|
| Tech | LinkedIn profiles (Apify), GitHub (Apify), Apollo for emails | |
| Healthcare / nursing / care | Inbound applicants from their own job ads, LinkedIn (Apify), the database | Nurses and carers are rarely findable by scraping. Ads and the database do most of the work. Indeed is used for job data only (its CV search needs the agency's own paid login). |
| Finance, sales, marketing | LinkedIn (Apify), Apollo | |
| Engineering, construction, trades, logistics | Inbound ads, the database, LinkedIn (Apify), Clay/Apollo for phone numbers | |
| Executive search | LinkedIn (Apify), Apollo + Clay for verified contacts | |
| Generalist | LinkedIn (Apify), Apollo | |

Country boards (Naukri, Reed, Seek, CV-Library): the user exports results from their own account and drops them in. The team never logs in as them.

Job data (salary benchmarks, matching contractors to live roles): LinkedIn Jobs, Indeed and Glassdoor through Apify, each under the credit guard.
