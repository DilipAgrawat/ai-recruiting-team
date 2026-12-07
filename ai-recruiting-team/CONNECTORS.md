# Connectors

The AI Recruiting Team works with whatever tools your agency connects to Claude. Each skill refers to a tool **category**, such as "the CRM", "email", "calendar" or "the scraper", and uses the tool you connected in that category. Nothing is hard-coded. You connect your own accounts, and the `connect-my-tools` skill walks you through it.

| Category | What it's used for | Supported tools |
|---|---|---|
| CRM / ATS | Candidates, jobs, pipeline, placements | Recruit CRM, Loxo, Manatal, Zoho Recruit, Recruiterflow, Crelate (official connectors) · Bullhorn, JobAdder, Vincere (Airtable working copy via CSV, or a third-party connector) · **Airtable or Google Sheets** (built for you if you have no ATS) · a local folder (no connection) |
| Email | Outreach, updates, feedback chasing, invoices | Gmail (sends after your approval; if the connector can only draft, emails wait in Drafts) · Outlook via Microsoft 365 (read-only until your admin enables write actions) |
| Calendar | Screening calls, interviews, check-ins | Google Calendar · Outlook Calendar |
| Scraper | Finding candidates on LinkedIn and GitHub, live job ads, salary benchmarks | **Apify** (paid plan recommended). Actors used are listed in `_system/apify-actors.md`; none need your LinkedIn login |
| People data | Verified emails and phone numbers, enrichment | Apollo.io · Clay |
| File storage | Reading CV files from folders | Google Drive · OneDrive |
| Meeting notes | Screening-call and intake transcripts | Any transcript tool, or paste the transcript |
| Chat (optional) | Morning briefing in a channel | Slack · Microsoft Teams |
| Accounting (optional) | Creating and tracking invoices | Intuit QuickBooks · Xero |

**Paid tools (Apify, Apollo, Clay)** are always used under the credit guard. The system shows the estimated cost, recommends an amount, asks before spending, caps every run, and logs the actual cost.
