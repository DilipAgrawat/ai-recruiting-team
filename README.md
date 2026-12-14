# AI Recruiting Team

**A free AI team for recruiting and staffing agencies. It runs inside Claude.**

It finds candidates, screens CVs, sends shortlists, books interviews, helps close offers, looks after placements, chases timesheets and invoices, and tells you every morning what needs your attention. It learns how your agency works in a 3-minute setup chat and gets better every time you correct it.

33 skills and 9 specialist agents, covering everything from sourcing to month-end. Free to use, MIT licensed.

> **Open-source version of a paid project.** We first built this system as a paid project for a recruiting firm. This repo is the open-source version of that system, released free so any agency can use it. Want a version built around your own agency? See [faastgrow.com](https://faastgrow.com).

---

## Install

Pick the app you use. Each one takes about 2 minutes.

### Claude Desktop (recommended)

You need a paid Claude plan (Pro, Max, Team or Enterprise).

1. Open Claude Desktop and click **Customize** → **Plugins**.
2. Click **Add** → **Add marketplace**, paste this and confirm:
   ```
   DilipAgrawat/ai-recruiting-team
   ```
3. Find **AI Recruiting Team** in the list and click **Install**.
4. Start a new **Cowork** task, choose a folder for your work (for example *Documents*), and type:
   > **Set up my recruiting team**

A plugin installed in Claude Desktop also appears in Claude Code on the same account the next time you start it.

### Claude Code

Paste these two lines into Claude Code, one at a time:

```
/plugin marketplace add DilipAgrawat/ai-recruiting-team
/plugin install ai-recruiting-team@faastgrow
```

Then run `/reload-plugins` (or restart Claude Code) and type **"Set up my recruiting team"**.

<details>
<summary>Other ways to install in Claude Code</summary>

One step, on Claude Code 2.1.275 or later:
```
/plugin install ai-recruiting-team --marketplace DilipAgrawat/ai-recruiting-team
```

From your terminal instead of a Claude Code session:
```
claude plugin marketplace add DilipAgrawat/ai-recruiting-team
claude plugin install ai-recruiting-team@faastgrow --scope user
```
</details>

### Other AI agents (Codex, Cursor, Gemini CLI and more)

The skills follow the open SKILL.md format, so you can add them to other agents with the [skills CLI](https://skills.sh):

```
npx skills add DilipAgrawat/ai-recruiting-team
```

This installs the 33 skills only. The 9 batch agents are a Claude feature, so very large jobs (for example screening 60 CVs at once) run more slowly elsewhere. Everything else works the same way.

### Updating

New versions don't install themselves. To get the latest:

- **Claude Desktop:** Customize → Plugins, open **AI Recruiting Team** and update it. If you don't see an update option, remove the plugin and install it again; your data isn't affected.
- **Claude Code:**
  ```
  /plugin marketplace update faastgrow
  /plugin update ai-recruiting-team@faastgrow
  ```
  then `/reload-plugins`.
- **Other agents:** `npx skills update`

Your agency's data, settings and learned rules live in your own folder, so updating never touches them.

---

## Your first 15 minutes

1. **"Set up my recruiting team."** A handful of quick questions about your agency. Everything else uses sensible defaults, and anything it still needs (fees, budgets, templates) it asks the first time a task needs it.
2. **"Connect my tools."** Click-by-click steps for your email, calendar, CRM, Apify and Apollo, tested one at a time. You can skip any of them and come back later.
3. **Your first real task.** Paste a job description, or drop in a pile of CVs.

**Want to see it work first?** Say **"try the demo"**. It runs on Northwind Talent, a made-up agency with 3 open jobs and 8 sample CVs. Nothing is sent and nothing costs money.

Not sure what to ask? Say **"what can you do?"** for the full menu.

## What it can do

Just ask in plain English.

| Department | Ask things like |
|---|---|
| 🔎 Find candidates | "Find me 40 senior Java devs in Austin for the Acme role" · "Who in our database fits this job?" · "Process today's applicants" · "Ask our placed candidates for referrals" |
| ✅ Screen | "Screen these CVs" · "Prep my call with Priya" · "Here's the call transcript, update her record" · "Send updates to everyone waiting" |
| 📤 Submit | "Submit Priya to Acme" · "Send Acme a shortlist" |
| 📅 Interviews | "Book Priya's interview" · "Prep Priya for Thursday" · "Chase interview feedback" · "Weekly update for Acme" |
| 🤝 Offers | "Help me close Priya's offer" · "Run her references" · "Prepare the paperwork" |
| 🌱 After placement | "Check in with this week's starters" · "Who's in their guarantee period?" · "Ask happy clients for reviews" |
| 🏗️ Staffing (contract/temp) | "Fill these 6 shifts" · "Chase missing timesheets" · "Whose certifications expire this month?" |
| 💰 Money | "Invoice this week's starts" · "Who owes us money?" · "Calculate commissions" · "Revenue forecast" |
| 📊 Run the business | "Morning briefing" · "Weekly dashboard" · "Clean up the database" |
| ⚙️ Your team | "Add a new job" · "Connect my tools" · "Show me what you've learned" · "Change my budget" |

Big requests run as a chain. Say **"fill this role"** and it sets up the job, searches your own database first (free), searches outside only if it needs more people (with your OK on cost), screens everyone, and brings you a shortlist to pick from.

## How you stay in control

- **It never spends money without asking.** Before any paid search (Apify, Apollo, Clay) it shows the cost and waits for your yes. Every run has a cap and your monthly budget is enforced.
- **You approve what goes out.** Messages to candidates and clients are shown as one batch: send all, edit, or skip. Until you say they're sent, they're drafts.
- **You make the hiring decisions.** Every score shows its evidence from the CV. Age, gender, family status and other protected details are never used, and a career gap is never held against anyone.
- **Your LinkedIn account is never touched.** Candidate data comes from Apify scrapers that don't use your login.
- **It learns from you.** Tell it what went wrong and what you'd have done instead, and it saves that as a rule. Say **"show me what you've learned"** to see, change or undo any rule.

## What you need

| | |
|---|---|
| **Claude** | A paid plan for Claude Desktop, or Claude Code. |
| **Email and calendar** (optional) | Gmail or Outlook, Google or Outlook Calendar. Without them, messages are written as ready-to-paste drafts. |
| **A CRM** (optional) | Recruit CRM, Loxo, Manatal, Zoho Recruit, Recruiterflow, Crelate and others. No ATS? It builds you a recruiting database in Airtable or Google Sheets, or works from plain files. |
| **Apify** (optional, paid plan recommended) | Lets it find candidates on LinkedIn and GitHub by itself, plus live job ads and salary data. |
| **Apollo or Clay** (optional) | Finds work emails and phone numbers. |

Full list: [CONNECTORS.md](ai-recruiting-team/CONNECTORS.md). No API keys are stored in the plugin, and the team never asks for passwords in chat.

## Where your data lives

- **Candidate records** go in your CRM, or in an Airtable or Google Sheet the team builds for you, or in plain CSV files.
- **The team's memory** is a folder called **`AI Recruiting Team`** in the folder you work in: your agency profile, notes, learned rules and logs, as files you can open any time. Nothing is sent anywhere else.

## What's inside

```
.claude-plugin/marketplace.json   the install catalog (what the commands above read)
ai-recruiting-team/
  .claude-plugin/plugin.json
  skills/      33 skills, one folder each (SKILL.md + references)
  agents/      9 batch agents for big jobs
  README.md, CONNECTORS.md
```

Skills by department: Front Desk (5), Sourcing (5), Screening (4), Submissions (2), Interviews (4), Offer and Close (3), Placement Care (2), Staffing Ops (3), Finance (2), Data and Reporting (3). The shared rules (data model, guardrails, credit guard, writing style, learning loop) live in `skills/setup-my-recruiting-team/references/system/` and are copied into your office folder at setup.

## Questions

- **Where does it come from?** It's the open-source version of a paid project we built for a recruiting firm. The same system, released free under the MIT License.
- **Is it really free?** Yes. You pay only for your own Claude plan and any paid tools you choose to connect (like Apify).
- **Does it work for contract and temp desks?** Yes: shifts, timesheets, compliance expiries and contract invoicing are built in. Perm-only agencies never see those parts.
- **Which countries?** It's built for the US, UK, EU, India and other markets, and it follows local privacy rules (GDPR, UK GDPR, DPDP) when contacting candidates.
- **Something not working?** Open an [issue](https://github.com/DilipAgrawat/ai-recruiting-team/issues).

---

Built by [FaastGrow](https://faastgrow.com). This is the open-source version of a paid project we built for a recruiting firm. Want it tailored to your agency? Get in touch at [faastgrow.com](https://faastgrow.com).

MIT License.
