---
name: connect-my-tools
description: >
  Gets the agency's tools connected (email, calendar, CRM or ATS, Airtable, Apify, Apollo, Clay)
  with plain click-by-click steps for Claude Desktop and Claude Code, tests each connection, fixes
  problems patiently and records what each tool can do. Use it whenever the user says "connect my
  tools", "connect Apify / Gmail / Outlook / my calendar / my ATS / Apollo / Clay / Airtable", "how
  do I connect", "it's not connecting", "check my connections", or another skill needs a tool that
  isn't connected.
metadata:
  version: "2.0.1"
  department: front-desk
---

# Connect My Tools

Get every tool the agency needs connected, with zero frustration. Act like a patient IT helper who never makes the user feel silly.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. Read `agency-profile.md` and `connections.md`.
2. Work out **which tools this agency needs**, from the profile:
   - CRM (from `crm_mode`/`crm_name`)
   - email and calendar
   - paid data tools (from `candidate_sources` and `job_data_sources`): Apify for LinkedIn, GitHub and job boards; Apollo; Clay
   - optional: Google Drive or OneDrive, Slack, QuickBooks or Xero
3. **Check what's already connected.** Try a harmless read with each tool, for example:
   - list the 3 most recent Apify runs
   - read the user's Apollo profile
   - list Airtable bases
   - read today's calendar
   - search the inbox for 1 email

   Never ask the user whether something is connected when you can check yourself.

## Show the plan

Show a short checklist in priority order: the tool the user's current or next task needs first, then the CRM target, then email and calendar, then enrichment (Apollo, Clay), then the optional ones:

```
Here's what I need to work at full speed:
✅ Gmail: connected
⬜ Google Calendar: 1 minute (lets me book interviews)
⬜ Airtable: 2 minutes (your recruiting database; I'll build it for you)
⬜ Apify: 3 minutes (lets me find candidates on LinkedIn and GitHub myself)
⬜ Apollo: 2 minutes (lets me find emails)
Shall we start with Google Calendar?
```

Then guide **one tool at a time**:
1. Ask which app they're in, if you can't tell: **Claude Desktop / claude.ai** or **Claude Code**.
2. Give the click-by-click steps from `references/connection-guides.md`, in short numbered lines with the exact button names.
3. End every guide with this line, word for word:
   > If anything looks different on your screen, or you get stuck, just tell me what you see and I'll walk you through it.
4. When they say done, **test it** with a harmless read and confirm in plain words: "✅ Apify is connected. I can see your account."
5. Update `connections.md` with:
   - the tool and its status
   - what it can actually do, as tested (e.g. "Gmail: drafts only, can't send" or "Gmail: can send after approval")
   - known limits (e.g. "Outlook: read-only, drafts saved to outbox")
   - the date
6. Move to the next tool. The user can say "later" for any tool. Note it, and remind them only when a task needs that tool.

## Special checks

- **Apify must be on a paid plan for real sourcing.** After connecting, check the plan or monthly usage limit if you can. If it's the free plan, say:
  > Your Apify account is on the free plan: $5 a month, and it stops completely when that's used. That's enough for a quick test but not for real sourcing. The cheapest paid plan (Starter) is plenty for most agencies; Apify Console → Billing shows the current price. Want to upgrade now or test first?

  On a paid plan, offer to set Apify's own monthly usage limit to match the agency's Apify budget: Apify Console → Billing → Limits → Edit limit. It's a second safety net on top of the credit guard. On the free plan the $5 cap already does this, so offer it as a step for right after they upgrade.
- **Microsoft 365 / Outlook:** it's read-only until a company admin turns on write tools. If sending or creating events fails, explain:
  > Outlook connected, but only for reading. Your Microsoft admin has to turn on 'write' actions. Until then I'll prepare your emails ready to paste.

  Record the limit.
- **Recruit CRM:** an admin must turn on MCP access (Admin Settings → Roles & Permissions). On the Pro plan, only owners and admins can use it.
- **Bullhorn:** Bullhorn's API policy doesn't allow AI tools to read or update its data without Bullhorn's written permission. Recommend Airtable as a working copy, synced by CSV export and import (see the guide). Don't push a third-party connector unless the user confirms they have Bullhorn's permission.
- **Loxo:** its connector is in beta. Some write actions can fail, and deletes are permanent. Mostly use Loxo for reading; keep writes for simple updates and confirm before any change.
- **Google Workspace (company accounts):** if Google blocks the sign-in, their Google admin must mark Claude as trusted (see the guide).

## Troubleshooting (when they say it's not working)

Ask what they see, then match the symptom:

| Symptom | Fix |
|---|---|
| Can't find the Connectors page | Paths change. Try Customize → Connectors, or in a chat click **+** → Connectors → Manage connectors |
| "Add custom connector" is missing | On Team/Enterprise plans an owner must add it. On the Free plan only 1 custom connector is allowed |
| Sign-in window closes, or nothing happens | Allow pop-ups, try again, or try in a different browser at claude.ai |
| Connected, but I still can't use it | Turn it on for this chat: **+** → Connectors → switch on. Then start a new chat |
| "Unauthorized" / 401 / token error | Remove the connector, add it again and sign in again. In Claude Code, run `/mcp` and re-authenticate |
| Apify runs fail with "insufficient credit" | The plan's monthly usage is used up; upgrade or wait for the new cycle |
| ATS says "permission denied" | Their ATS admin must turn on AI/MCP access for their role |
| Plugin installed but tools aren't connected | Installing doesn't sign in to tools. Connect each tool separately |

If none of these fixes it, offer the simplest working fallback, for example "Export a CSV from your ATS and drop it here", and note it in `connections.md`. Never ask the user to paste passwords or API keys into the chat. If an API key is truly needed, as with some Claude Code setups, tell them where to put it (the terminal command), never in chat.

## Mid-task requests

When another skill needs a missing tool, ask once:
> To do this myself I need **Apify** connected. It takes about 3 minutes. Want the steps? (Or I can do a smaller version using your own database.)

If the database has already been searched in this task, offer the other fallback instead: profiles or an export they drop in `imports/`.

Pick up the original task as soon as the tool is connected.

## Finish

Summarize what's connected, what each unlocks, and what was skipped:
> You're set: I can now source, email, book interviews and update Airtable on my own. Apollo is skipped for now; I'll remind you when I need emails.

End with one ask: the first real task, for example "Want me to search your database for the Acme role now?"
