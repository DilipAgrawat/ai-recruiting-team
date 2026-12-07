# CRM Builder: create the agency's recruiting database automatically

Use this when `crm_mode` is `airtable` or `sheets` and the tool is connected. Build it without asking the user to do anything except confirm the name.

## Airtable

1. Find the user's workspaces. If there's more than one, ask which one to use (multiple choice).
2. Create a base named **"AI Recruiting Team"**. If that name is already taken, use "AI Recruiting Team – <Agency>".
3. Create the tables below. The column lists are in `system/data-model.md`. Use these field types:

| Table | Primary field | Field types to set |
|---|---|---|
| Candidates | `full_name` | email → Email · phone → Phone · linkedin_url, github_url, other_url → URL · skills, tags → Multiple select (or long text) · years_experience, salary_expectation → Number · consent_status, source, work_mode_preference → Single select · privacy_notice_sent, do_not_contact → Checkbox · created, last_updated → Date · everything else → Single line / Long text |
| Jobs | `role_title` | status, employment_type, work_mode, priority, exclusivity → Single select · salary_min/max, fee_pct → Number · opened, target_start → Date |
| Clients | `company` | contact_email → Email · fee_pct, payment_terms_days, guarantee_days → Number · contact_role → Single select · terms_signed → Checkbox |
| Pipeline | `pipeline_id` | link to Candidates and Jobs where linked records are supported, otherwise text IDs · stage → Single select with the stages from the data model · score → Number · stage_date, next_action_due, last_contact → Date |
| Placements | `placement_id` | money fields → Number/Currency · dates → Date · invoice_status, placement_status → Single select |
| Contractors | `full_name` | only if `business_model` is contract or both |
| Invoices | `invoice_no` | contract/temp billing; only if `business_model` is contract or both · amount → Currency · dates → Date · invoice_status → Single select |
| Activity Log | `summary` | date → Date · actor, channel → Single select |

4. If interfaces or views are supported, create these views:
   - Pipeline **"By stage"** (grouped by stage)
   - Pipeline **"Due today"** (filter: next_action_due ≤ today)
   - Placements **"Unpaid invoices"**
   - Placements **"In guarantee"**
5. Record the base ID and table IDs in `agency-profile.md` (`crm_location`) and `connections.md`.
6. Tell the user: "Your recruiting database is ready in Airtable as 'AI Recruiting Team'. You can open it any time and see everything I do."

## Google Sheets

1. Create a spreadsheet named **"AI Recruiting Team"** in their Drive.
2. Create one tab per table (Candidates, Jobs, Clients, Pipeline, Placements, Contractors and Invoices if needed, Activity Log), with the column headers from the data model in row 1. Freeze row 1.
3. If formatting is possible, add a dropdown for `stage` on Pipeline.
4. Record the spreadsheet URL in `agency-profile.md` and `connections.md`.
5. If the connected tools can't create spreadsheets, create the CSVs in the office folder and tell the user: "Upload these to Google Sheets (File → Import), then send me the link." Accept the link and switch to it.

## Importing existing data

If the user has an existing spreadsheet or ATS export (CSV/XLSX):
1. Read it and map its columns to the data model. Show the mapping in a small table and ask "Look right?"
2. Before importing, deduplicate by email or LinkedIn URL.
3. Import, then report: "Imported 1,284 candidates (37 duplicates merged) and 12 open jobs."

## Moving from the office folder to the new CRM

Setup starts everyone in folder mode so work can begin immediately. Once Airtable or Sheets is connected and built:
1. Copy every row from the office CSVs into the matching tables, deduplicating by email or LinkedIn URL.
2. Switch `crm_mode` to the target in `agency-profile.md` and note the date in `connections.md`.
3. Tell the user: "Moved 46 candidates and 3 jobs into Airtable. From now on that's where everything lives."

## Bullhorn working copy

Bullhorn's API policy doesn't allow AI tools without Bullhorn's written permission. Instead, the agency exports a list, the team works on it in Airtable, and changes go back by import.
1. **Export:** in Bullhorn, open the Candidates (or Jobs) list, filter to what's relevant (for example, active candidates updated in the last 12 months), select the records, and use the list's export option to save a CSV. Menus vary by Bullhorn version and permissions. If the user's screen looks different, ask what they see and guide them from there. Some accounts need an admin to allow exports.
2. **Import:** the user drops the CSV in the office folder, and you load it into Airtable (see "Importing existing data").
3. **Sync back:** each week, or on request, write a `bullhorn-updates-<date>.csv` with new notes and stage changes in Bullhorn's import column names, for the user to import.
4. Suggest a weekly refresh, and add it to the morning briefing on Mondays.
