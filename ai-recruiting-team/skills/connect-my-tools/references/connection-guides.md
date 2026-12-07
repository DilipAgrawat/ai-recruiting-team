# Connection Guides (checked December 2026)

Give users only the guide they need, in short numbered steps. Button names change over time. If the user sees something different, ask what they see and adapt.

## The two ways to connect

### A. Claude Desktop or claude.ai: "directory" connectors (most tools)
1. Open Claude and go to **Customize → Connectors**. You can also click **+** in a chat → **Connectors** → **Manage connectors**.
2. Click **+** (Browse connectors) and search for the tool's name.
3. Click it, then **Connect**.
4. Sign in to the tool in the window that opens and click **Allow** / **Authorize**.
5. Back in your chat, check it's switched on: **+** → **Connectors** → toggle on.

**Team or Enterprise plan:** an owner first adds the tool under **Organization settings → Connectors → Browse connectors → Add to your team**. Then each person connects their own account.

### B. Claude Desktop or claude.ai: "custom" connectors (tools not in the directory, using a web address)
1. **Customize → Connectors** → **+ Add** → **Add custom connector**.
2. Paste the web address from the guide below exactly, then click **Continue**.
3. Check the name. Keep **OAuth** as the sign-in method unless the guide says otherwise.
4. Click **Add**, then **Connect**, and sign in.

The Free plan allows 1 custom connector. On Team and Enterprise plans an owner adds it under Organization settings.

### C. Claude Code
- **Easiest:** connect the tool in Claude Desktop or claude.ai first, using the same Claude account. Claude Code picks it up automatically. In Claude Code, type `/mcp` to see it listed as connected.
- **Direct:** in a terminal, not inside Claude, run:
  `claude mcp add --transport http <name> <web address>`
  Then start `claude`, type `/mcp`, pick the tool and sign in. It should show **Connected**.

### Installing this plugin (for reference)
- **Claude Desktop:** Cowork tab → **Customize** → **Plugins** → **Add** → **Upload plugin**, then choose the plugin file (zip). Needs a paid Claude plan.
- **Claude Code:** see the README.
- Installing the plugin does **not** connect its tools. Connect each tool as described here.

---

## Email and calendar

**Gmail / Google Calendar / Google Drive:** directory connectors (method A). Search "Gmail", then "Google Calendar", then "Google Drive" if needed, connect each, and sign in with Google.
- Gmail can read and draft. Whether it can also **send** depends on the connector version, so test it after connecting and record the answer. If it's drafts only, approved emails wait in Gmail Drafts for one click.
- Google Calendar can find free time and create invites.
- **Company Google account blocked?** Your Google admin opens admin.google.com → Security → Access and data control → API controls → Manage third-party app access and marks **Claude** as **Trusted**. It can take about 15 minutes to take effect.

**Outlook / Microsoft 365 (mail, calendar, OneDrive):** directory connector (method A). Search "Microsoft 365", click Connect, choose **Work or school account**, and sign in.
- **Company accounts:** a Microsoft (Entra) Global Administrator must approve Claude once for the whole company.
- It starts **read-only**. To let the system send emails and book meetings, the admin turns on the write actions. Until then the system writes emails ready to paste.

## Data and sourcing tools

**Apify** (finds candidates on LinkedIn and GitHub, and pulls job ads)
1. If you don't have an account, create one at apify.com. **Choose the Starter plan** (the cheapest paid plan; the pricing page shows today's price). The free plan ($5 of usage a month) stops completely when it runs out.
2. In Claude: method A, search **"Apify"** → Connect → sign in to Apify → Allow.
3. Recommended safety net: in Apify Console go to **Billing → Limits → Edit limit** and set your monthly maximum, for example $30.
- Claude Code: `claude mcp add --transport http apify https://mcp.apify.com`, then `/mcp` → sign in.

**Apollo.io** (finds verified emails and phone numbers)
- Method A: search **"Apollo.io"** → Connect → sign in to Apollo.
- Enrichment uses your Apollo credits; phone numbers cost more. Some features depend on your Apollo plan.
- Claude Code: connect in claude.ai first, then check with `/mcp`.

**Clay** (enrichment and data waterfalls)
- Method A: search **"Clay"** → Connect → sign in to Clay. New connections get 500 free credits. After that it uses your Clay credits.
- Claude Code: `claude mcp add --transport http clay https://api.clay.com/v3/mcp`, then `/mcp`.

## Your candidate database (CRM / ATS)

**Airtable** (recommended if you have no ATS; the system builds the base for you)
- Method A: search **"Airtable"** → Connect → sign in and allow access to your workspace.

**Google Sheets**
- In a chat: **+** → **Connectors** → turn on **Google Sheets**, or ask "make me a Google Sheet" and Claude will offer to connect it. Google Drive can also read Sheets.

**Recruit CRM**
1. Your Recruit CRM admin turns on **MCP Access**: Admin Settings → User → Roles & Permissions. Choose Read & Write for full automation. On the Pro plan, only account owners and admins can use it.
2. In Claude: method A, search **"Recruit CRM"** → Connect → Authorize. Or use method B with `https://agent.recruitcrm.io/mcp`.
- Old API-key connections no longer work. Remove them and reconnect.

**Manatal** (needs the Enterprise Plus plan)
- In Manatal: Settings → **Manatal MCP** → Claude card → **Connect with Claude** → **Connect to Claude** → sign in.
- Or in Claude: method A, search **"Manatal"**.

**Loxo** (Professional plan and above; connector is in beta)
1. Find your agency's short name ("slug"), usually in your Loxo web address: `app.loxo.co/<your-agency>`.
2. Method B with `https://app.loxo.co/api/<your-agency>/mcp` → sign in with Loxo.
- Works best for reading. Some write actions may fail, and deletes are permanent.

**Recruiterflow**
1. Your admin turns on access: Settings → Integrations → **AI assistants (MCP)**. Switch on "Allow changes" for updates.
2. Method B: name "Recruiterflow", address `https://recruiterflow.com/api/mcp` → Add → Connect → log in → **Allow**.

**Crelate** (beta)
- Method B with `https://mcp.crelate.com/mcp` → sign in → choose the permissions on Crelate's screen. Each user connects their own account.

**Zoho Recruit**
1. Go to mcp.zoho.com → **Create MCP Server** → **Tools** → **Add Tools** → choose **Zoho Recruit** → select the tools → **Add Now**.
2. In the **Connect** section, copy your server's web address.
3. Method B: paste that address → Add → Connect → sign in to Zoho.

**Bullhorn**
- Bullhorn's API policy forbids AI tools from reading or updating Bullhorn data without **Bullhorn's written permission**.
- **Recommended:** keep Bullhorn as your system of record, and let the AI team work in an Airtable copy:
  1. In Bullhorn, export your candidates and jobs to CSV.
  2. Drop the files here; the system imports them into Airtable.
  3. Re-export weekly, or whenever you want a refresh.
  4. The system produces an "updates" CSV you can import back into Bullhorn.
- If you already have Bullhorn's written permission, third-party connectors such as **hyreflow** (`https://recruit.hyreflow.ai/api/v2/mcp`) or **CData Connect AI** (search "CData" in the directory) can connect it.

**JobAdder / Vincere**
- No official connector yet. Either use a third-party connector (hyreflow lists both), or use the Airtable working copy with CSV export and import, the same way as for Bullhorn.

## Optional

- **Slack** (morning briefings in a channel): method A, search **"Slack"**. Claude Code: `claude mcp add --transport http slack https://mcp.slack.com/mcp`.
- **QuickBooks**: method A, search **"Intuit QuickBooks"**. **Xero**: method A, search **"Xero"**. Both are used for invoices.
- **Google Drive / OneDrive**: for reading CV files from a folder. Google Drive is under Google above; OneDrive comes with Microsoft 365.
