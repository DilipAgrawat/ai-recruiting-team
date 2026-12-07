# Data Model: the office folder, CRM tables and pipeline stages

## Office folder layout

```
AI Recruiting Team/
  agency-profile.md        ← who the agency is and how it works (from setup)
  connections.md           ← connected tools, what each can do, known limits
  credits-log.csv          ← every paid tool run
  activity-log.csv         ← one line per action taken
  candidates.csv           ← master candidate database (folder mode)
  jobs.csv                 ← all jobs (folder mode)
  clients.csv              ← client companies and contacts (folder mode)
  pipeline.csv             ← candidate × job × stage (folder mode)
  placements.csv           ← placements, invoices, guarantees (folder mode)
  contractors.csv          ← contract/temp workers on assignment (folder mode)
  invoices.csv             ← contract/temp client invoices (folder mode; perm invoices live on placements)
  _system/                 ← these rule files (copied in at setup; don't edit by hand)
  playbook/
    lessons/<skill>.md     ← rules learned from feedback, one file per skill
    lessons/client-<slug>.md   ← rules for one client
    templates/             ← the agency's own message and CV templates
  jobs/<client-slug>-<role-slug>/
    job-brief.md
    candidates/<firstname-lastname>.md
    submissions/           ← formatted CVs and write-ups sent to the client
    interviews/            ← prep packs, feedback notes
    assessments/           ← skills tests, rubrics and answers
    paperwork/             ← offer and onboarding drafts (when no Drive is connected)
    longlist-<date>.md, rediscovery-<date>.md, shortlist-<date>.md, applicants-<date>.md, onboarding-<name>.md   ← working lists and checklists
  candidates/<firstname-lastname>.md   ← people not yet tied to a job
  imports/                 ← exports the user drops in (ATS, job boards, LinkedIn Recruiter, spreadsheets)
  outbox/                  ← messages for copy-paste when email isn't connected
  reports/  briefings/  invoices/
```

Slugs are lowercase with hyphens. A job folder is `<client-slug>-<role-slug>`, for example `acme-corp-senior-java-developer`. If the client isn't named, use a short description instead, for example `fintech-bengaluru-senior-java-developer`, and rename the folder once the name is known.
Dates are always `YYYY-MM-DD`.
Money is a plain number plus a `currency` column.

## IDs

Candidates `C-0001`, jobs `J-0001`, clients `CL-0001`, pipeline rows `P-0001`, placements `PL-0001`, contractors `K-0001`, invoices `INV-0001`.
To get the next free ID, read the highest existing one. In ATS mode, use the ATS's own IDs and store them in the same columns.

## Tables

The same columns are used in all three CRM modes:
- folder mode: CSV headers
- Airtable: fields
- Google Sheets: tabs

**candidates:** `candidate_id, full_name, headline, current_title, current_company, location, email, phone, linkedin_url, github_url, other_url, skills, years_experience, salary_expectation, currency, notice_period, work_authorization, work_mode_preference, source, source_detail, consent_status, privacy_notice_sent, do_not_contact, tags, created, last_updated, notes_file`

- `consent_status` is one of: `none`, `contact_ok`, `submit_requested:<client-slug>`, `submit_ok:<client-slug>`, `withdrawn` (client slug as in the job-folder name, e.g. `submit_ok:acme-payments`).
- `source` is one of: `database`, `linkedin`, `indeed`, `github`, `apollo`, `clay`, `referral`, `inbound`, `other`.

**jobs:** `job_id, client_id, client_name, role_title, location, work_mode, employment_type, salary_min, salary_max, pay_rate_max, bill_rate, rate_unit, currency, fee_pct, fee_flat, exclusivity, priority, status, opened, target_start, hiring_manager, hiring_manager_email, interview_stages, brief_file`

- `employment_type` is `perm`, `contract` or `temp`.
- Perm jobs use `salary_min/max`. Contract and temp jobs use `pay_rate_max` (what the worker gets) and `bill_rate` (what the client pays), with `rate_unit` set to `hour`, `day` or `month`. If a pasted job gives one rate and doesn't say which kind, record it in the job brief as "rate given: X (pay or bill? ask)" and never guess.
- `target_start` may be `asap` instead of a date.
- `status` is `open`, `on_hold`, `filled` or `closed`.

**clients:** `client_id, company, website, contact_name, contact_title, contact_email, contact_phone, contact_role, fee_pct, payment_terms_days, guarantee_type, guarantee_days, terms_signed, notes`

- `contact_role` is `hiring_manager`, `hr`, `finance` or `founder`. Use one row per contact.

**pipeline:** `pipeline_id, candidate_id, candidate_name, job_id, client_name, role_title, stage, stage_date, score, owner, next_action, next_action_due, last_contact, reason_if_closed`

**placements:** `placement_id, candidate_id, candidate_name, job_id, client_id, client_name, role_title, employment_type, offer_accepted_date, start_date, salary, currency, fee_pct, fee_amount, invoice_no, invoice_date, invoice_due, invoice_status, paid_date, guarantee_days, guarantee_end, placement_status, recruiter, commission_pct, commission_amount, notes`

- `invoice_status` is `not_sent`, `sent`, `overdue`, `paid` or `disputed`.
- `placement_status` is `pre_start`, `started`, `guarantee_complete`, `fell_through` or `left_in_guarantee`.

**contractors:** `contractor_id, candidate_id, full_name, role_title, client_name, assignment_start, assignment_end, pay_rate, bill_rate, rate_unit, currency, timesheet_frequency, last_timesheet_week, timesheet_status, compliance_items, next_expiry_item, next_expiry_date, availability, status`

- `timesheet_status` is `received`, `approved`, `missing` or `disputed`.
- `status` is `on_assignment`, `available`, `ending_soon` or `inactive`.

**invoices** (contract/temp billing only): `invoice_no, client_id, client_name, period_start, period_end, contractor_ids, hours, amount, currency, invoice_date, invoice_due, invoice_status, paid_date, notes`

- `invoice_no` shares the `INV-` sequence with perm invoices on placements.
- `invoice_status` uses the same values as placements.

**activity-log:** `date, time, actor, action, candidate_id, job_id, client_name, channel, summary`

- `actor` is `ai` or `user`.

**credits-log:** `date, tool, task, units_requested, est_cost, actual_cost, currency, results, approved_by_user, month_to_date`

## Pipeline stages (in order)

| Stage | Meaning |
|---|---|
| Sourced | Found and saved; not contacted yet |
| Contacted | First outreach sent |
| Interested | Replied positively or applied |
| Screened | Screening call or CV screen done and passed |
| Submitted | CV sent to the client (consent recorded) |
| Client Interview | In the client's interview process (note the round in `next_action`) |
| Offer | Offer made or expected |
| Placed | Offer accepted |
| Started | Day 1 happened |
| Guarantee Complete | Guarantee period passed; the fee is safe |
| Rejected | Not moving forward (reason required: by agency, by client or by candidate) |
| Withdrawn | Candidate pulled out (reason required) |
| On Hold | Paused (reason required) |

## File templates

**job-brief.md**
```
# <Role> — <Client or short description if confidential>
Job ID · Status · Opened · Fee/rate · Exclusivity · Priority
Items marked (suggested) are our read, not the client's words.
## The role in one paragraph
## Must-haves (3–5)            ← what they'll actually hire on, stated as things the person has done
## Strong pluses               ← including client-listed items we suggest treating as flexible
## Deal-breakers               ← location/work mode, pay ceiling, right to work, notice, shifts, licences
## Pay & package               ← range or rate (pay vs bill), bonus, equity, benefits; salary check result
## Location & work mode
## Interview process           ← stages, who, how fast
## Selling points              ← why a happy person would move (specifics only)
## Fillability                 ← High/Medium/Low, the factors, 1–2 levers
## Questions for the client    ← what only the hiring manager can answer
## Sector specifics            ← registrations/checks, contract terms, notice/buyout… (only if relevant)
## Target companies / titles
## Search plan                 ← sources in order, titles, skills, locations, targets, exclusions, volume, last run
## Notes from the hiring manager
## Changes                     ← dated log of updates
```

**candidates/<name>.md**
```
# <Full Name> — <Current title> @ <Company>
IDs · Location · Contact · Links · Source · Consent status
## Summary (3 lines)
## Experience highlights
## Skills
## Scorecards              ← one per job: score, evidence, gaps, questions to ask
## Screening notes
## Motivations & must-haves ← why they'd move, salary, notice, deal-breakers
## History                 ← dated log of every contact and stage change
```

## agency-profile.md keys (set in setup)

Machine-readable keys sit at the top of the file in a fenced `yaml` block. After it come a plain-English "How this agency works" section and a **"Still to learn"** table.

Values that feed money documents (fees, rebate bands, margins) can use a country default to show in summaries, but if the user gave a partial answer ("12-week sliding scale, not sure of the bands"), keep the missing part `# TODO` rather than inventing it. Every value the user didn't actually tell you is written with a trailing comment `# default` (a sensible guess for their country) or `# TODO` (no safe guess). Skills treat `# default` values as usable but unconfirmed. The first time a task depends on one, such as an invoice using the fee, confirm it in one line ("I've got your fee as 20%. Right?"). Then drop the comment and remove the row from "Still to learn".

```yaml
agency_name:
user_name:                   # the person using the team
user_role:                   # owner, recruiter, ops manager...
owner_name:                  # if different from the user
team: []                     # names + roles
niche:                       # tech, healthcare, finance, construction, logistics, executive, generalist...
roles_placed: []
countries: []                # drives currency, legal rules and job boards
cities: []
timezone:                    # ask only when the country has several
business_model: perm | contract | both
currency:
# --- perm terms (confirm at first offer/invoice)
default_fee_pct:
fee_notes:                   # exceptions, e.g. "existing clients (before 2026-12-06) stay at 22%"
fee_basis:                   # e.g. first-year base salary, annual CTC
guarantee_type: free_replacement | sliding_rebate | refund | none
guarantee_days:
rebate_schedule:             # e.g. "wk1-4 100%, wk5-8 50%, wk9-12 25%"
invoice_trigger: start_date | offer_accepted
payment_terms_days_perm:
# --- contract/temp terms (confirm at first booking/timesheet)
temp_pricing: margin | markup   # margin = amount over pay (e.g. £5/hr) or % of the charge rate; markup = % added to the pay rate (50% markup ≈ 33% margin)
temp_margin_or_markup:       # e.g. "£4-6/hr" or "25%"
contract_rate_unit:          # hour, day, month
typical_contract_length:     # e.g. 6-12 months
contractor_engagement:       # US: W-2 / 1099 / C2C; UK: PAYE / umbrella / Ltd; India: payroll / third-party. Ask at first booking
timesheet_frequency:         # weekly, fortnightly, monthly
temp_invoice_frequency:      # weekly, monthly
payment_terms_days_temp:
compliance_needs: []         # e.g. DBS, NMC PIN, right to work, mandatory training
# --- people
commission_rules:            # TODO until finance needs it
# --- data and tools
crm_mode: ats | airtable | sheets | folder    # what is in use right now
crm_target:                  # what they chose; e.g. airtable (pending connection)
crm_name:                    # e.g. Recruit CRM, Airtable base "AI Recruiting Team"
crm_location:                # base ID / sheet URL / "office folder"
existing_data:               # where their candidates live today, e.g. "Google Sheet + LinkedIn Recruiter Lite", "Naukri exports"
email_tool: gmail | outlook | none
calendar_tool: google | outlook | none
candidate_sources: []        # database, linkedin, github, apollo, clay, inbound_ads, job_board_exports
job_data_sources: []         # linkedin_jobs, indeed, glassdoor
# --- how they work
submission_format:           # anonymized_template | original_no_contacts | original
approval_style: every_batch | routine_auto | exceptions_only
auto_send: []                # message types allowed to go without asking, e.g. [timesheet_reminders, shift_reminders]
tone:                        # e.g. warm + direct, formal, casual
sign_off:                    # exactly as they sign messages
style_sample:                # path to playbook/templates/style-sample.md if they pasted one
budgets:                     # set at the first paid run, not in setup (see credit-guard)
  apify_monthly_usd:
  apify_per_run_usd:
  apollo_monthly_credits:
  apollo_per_run_credits:
  clay_monthly_credits:
  clay_per_run_credits:
working_hours:
```

**"Still to learn" table** (below the summary): `what | default in use | ask when`. Example row: `Perm fee | 20% (US typical) | before the first invoice or offer`. Skills check this table, and ask a question when its "ask when" moment arrives.
