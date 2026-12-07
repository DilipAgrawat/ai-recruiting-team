# Agency profile: Northwind Talent

> **Demo data, fictional.** Northwind Talent, its clients, candidates and contractors are made up for demonstration. No real people or companies. Nothing is connected, nothing is sent and nothing costs money. "Today" in this demo is 2026-12-06.

Set up 2026-05-04. Everything below was confirmed by Dana, so nothing carries a `# default` mark except where noted.

```yaml
agency_name: Northwind Talent
user_name: Dana Whitfield
user_role: owner
owner_name: Dana Whitfield
team:
  - name: Dana Whitfield
    role: founder; owns clients, closes offers, runs the Corvid contract desk
  - name: Sam Ortiz
    role: recruiter; sources and screens, owns the Brightline job
niche: tech
roles_placed: [Backend Engineer, Data Engineer, Platform / DevOps Engineer, Site Reliability Engineer, QA Automation Engineer]
countries: [United States]
cities: [Austin TX, remote US]
timezone: America/Chicago
business_model: both
currency: USD
# --- perm terms
default_fee_pct: 20
fee_notes: "Lakeway Software: net 60 payment terms and a 60-day guarantee (their procurement's terms, signed 2026-07-10). On every perm deal the replacement guarantee only applies if the invoice is paid within terms (terms of business, section 6)."
fee_basis: first-year base salary
guarantee_type: free_replacement
guarantee_days: 90
rebate_schedule:                     # n/a: free replacement only, no refunds or rebates
invoice_trigger: start_date
payment_terms_days_perm: 30
# --- contract/temp terms
temp_pricing: markup
temp_margin_or_markup: "35% markup on the pay rate (agreed range 30-40%)"
contract_rate_unit: hour
typical_contract_length: 6-12 months
contractor_engagement: W-2 (Northwind is the employer of record; payroll runs through its payroll provider)
timesheet_frequency: weekly
temp_invoice_frequency: monthly
payment_terms_days_temp: 30
compliance_needs: [background check, Corvid site safety induction, AWS certification (Corvid cloud roles)]
# --- people
commission_rules: "Sam earns 10% of the fee on perm placements Sam owns, paid when the client pays. If one recruiter sources and the other owns the client, the commission splits 50/50. Contract desk: no commission."
# --- data and tools
crm_mode: folder
crm_target: airtable                 # chosen; not connected in the demo, so the CSVs here are the CRM
crm_name: Office folder (demo)
crm_location: office folder
existing_data: this office folder (demo)
email_tool: none                     # demo: drafts go to outbox/
calendar_tool: none                  # demo: interview times are proposed in message text
candidate_sources: [database, inbound_ads, linkedin, github, referral]
job_data_sources: [linkedin_jobs, indeed, glassdoor]
# --- how they work
submission_format: anonymized_template
approval_style: routine_auto
auto_send: [timesheet_reminders]
tone: warm + direct
sign_off: "Dana Whitfield · Northwind Talent · (512) 555-0142"
style_sample: playbook/templates/style-sample.md
budgets:
  apify_monthly_usd: 30
  apify_per_run_usd: 5
  apollo_monthly_credits: 1000
  apollo_per_run_credits: 100
  clay_monthly_credits: 0            # no Clay
  clay_per_run_credits: 0
working_hours: Mon-Fri 08:30-18:00 CT
```

## How this agency works

Northwind Talent is a two-person tech recruiting agency in Austin, Texas. **Dana Whitfield** founded it and runs it: she owns the client relationships, closes offers and runs the contract desk. **Sam Ortiz** sources and screens, and owns the Brightline Health job. They place mid-to-senior backend, data, platform and SRE engineers with Austin companies and some remote-US roles.

**Perm.** Contingency, 20% of first-year base salary, invoiced on the start date, net 30. The guarantee is a **90-day free replacement, not a refund**, and it only holds if the client pays the invoice within terms. One exception: Lakeway Software is on net 60 with a 60-day guarantee, because their procurement team wouldn't sign anything else.

**Contract desk.** One client, Corvid Logistics (freight and warehousing, Round Rock). Northwind employs the contractors on W-2 and bills Corvid hourly at about a 35% markup on the pay rate, invoiced monthly, net 30. Timesheets are weekly: a week is recorded by its Monday (week commencing), and each timesheet is due **Friday 17:00** for that week. Jessie Lam at Corvid approves them. Corvid requires a background check and its site safety induction for everyone, and a current AWS certification for anyone on the cloud team.

**Clients right now.** Acme Payments (fintech; Kai Nakamura started there in November, and now the Senior Backend Engineer job), Brightline Health (health tech, first job with us), Corvid Logistics (contract desk) and Lakeway Software (one past placement; the invoice is late).

**Messages.** Short and human, one clear ask, no corporate language. Dana signs as "Dana Whitfield · Northwind Talent · (512) 555-0142". Clients get anonymized CVs on the Northwind template. Dana approves every outreach batch and every client message; timesheet reminders to contractors are the one thing allowed to go without asking.

**Money.** Dana keeps paid tools cheap: Apify up to $30 a month ($5 a run), Apollo up to 1,000 credits a month (100 a run), no Clay. Price shown and a yes asked before any paid run.

## Still to learn

| What | Default in use | Ask when |
|---|---|---|
| Overtime for Corvid contractors | Not billed; regular hours only, up to 40 a week | The first timesheet with more than 40 hours |
