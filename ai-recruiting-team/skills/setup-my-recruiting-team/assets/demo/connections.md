# Connections

> **Demo data, fictional.** This is demo mode: **nothing is connected**. The team never runs paid tools or sends real messages here; every message goes to `outbox/` instead.

Last updated 2026-12-06. Connections are made in Claude's connector settings (say "connect my tools"); passwords and API keys never go in chat or in this folder.

| Tool | Status | What it will unlock | Known limits |
|---|---|---|---|
| Office folder (CSV files) | in use (demo) | The recruiting database: candidates, jobs, clients, pipeline, placements, contractors, activity log | `crm_mode: folder`. Airtable is the chosen target (`crm_target`) but isn't connected in the demo |
| Airtable | not connected (demo) | The "AI Recruiting Team" base, easier to view and filter than CSVs | Free plan holds about 1,000 records per base |
| Gmail | not connected (demo) | Drafting and sending approved messages, reading candidate and client replies | Until connected, messages are written to `outbox/` for copy-paste |
| Google Calendar | not connected (demo) | Free/busy and interview invites, today's interviews in the morning briefing | Until connected, times are proposed in the message text and interviews are read from the pipeline |
| Apify | not connected (demo) | Finding new candidates: LinkedIn public profiles, GitHub; job-market data from LinkedIn Jobs, Indeed, Glassdoor | Never run in demo mode. Budget $30/month, $5 a run, price shown and approved first. Scrapers never use Dana's LinkedIn login |
| Apollo | not connected (demo) | Work emails and phones for shortlisted candidates | Never run in demo mode. Budget 1,000 credits/month, 100 a run |
| LinkedIn Recruiter Lite | manual only, never connected | Stays Dana's and Sam's to use by hand | The team never logs into it or messages from it. Profiles saved as PDF can be dropped in `imports/` |
