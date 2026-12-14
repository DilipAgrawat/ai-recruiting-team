# AI Recruiting Team

**An AI team for recruiting and staffing agencies. It runs inside Claude.**

It sources candidates, screens CVs, submits shortlists, books interviews, closes offers, looks after placements, chases timesheets and invoices, and tells you every morning what needs your attention. It learns your agency in a 3-minute setup chat and gets better every time you correct it.

Built by [FaastGrow](https://faastgrow.com).

> **Open-source version of a paid project.** We first built this system as a paid project for a recruiting firm. This is the open-source version of that system, released free under the MIT License.

---

## Install (2 minutes)

**Claude Desktop** (recommended; requires a paid Claude plan)
1. Click **Customize** → **Plugins** → **Add** → **Add marketplace**, and enter `DilipAgrawat/ai-recruiting-team`.
2. Install **AI Recruiting Team** from the list.
3. Start a Cowork task, choose a folder for your work, such as Documents, and say: **"Set up my recruiting team."**

**Claude Code**
```
/plugin marketplace add DilipAgrawat/ai-recruiting-team
/plugin install ai-recruiting-team@faastgrow
```
Or in one step on Claude Code 2.1.275 or later: `/plugin install ai-recruiting-team --marketplace DilipAgrawat/ai-recruiting-team`. A plugin installed in Claude Desktop also appears in Claude Code on the same account.

**Other agents** (Codex, Cursor and more): `npx skills add DilipAgrawat/ai-recruiting-team` installs the skills (not the batch agents).

Full instructions: [github.com/DilipAgrawat/ai-recruiting-team](https://github.com/DilipAgrawat/ai-recruiting-team).

Installing the plugin doesn't connect your tools. The team walks you through that next.

## First 15 minutes

1. **"Set up my recruiting team."** It asks a handful of quick questions about your agency and uses sensible defaults for the rest. Anything it still needs to know (fees, budgets, templates) it asks the first time a task needs it.
2. **"Connect my tools."** You get click-by-click steps for your email, calendar, CRM, Apify, Apollo and so on, and each one is tested.
3. **Your first task:** paste a job description, or drop in a pile of CVs.

Want to see it work first? Say **"try the demo"**. It runs on a fictional agency, Northwind Talent, with no setup and nothing sent.

## What it can do

Just ask in plain English. Say **"what can you do?"** for the full menu.

| Department | Ask things like |
|---|---|
| 🔎 Sourcing | "Find me 40 senior Java devs in Austin for the Acme role" · "Who in our database fits this job?" · "Process today's applicants" |
| ✅ Screening | "Screen these CVs" · "Prep my call with Priya" · "Here's the call transcript" · "Send updates to everyone waiting" |
| 📤 Submissions | "Submit Priya to Acme" · "Send Acme a shortlist" |
| 📅 Interviews | "Book Priya's interview" · "Prep Priya for Thursday" · "Chase interview feedback" · "Weekly update for Acme" |
| 🤝 Offer and close | "Help me close Priya's offer" · "Run her references" · "Prepare the paperwork" |
| 🌱 Placement care | "Check in with this week's starters" · "Who's in their guarantee period?" |
| 🏗️ Staffing ops | "Fill these 6 shifts" · "Chase missing timesheets" · "Whose certifications expire this month?" |
| 💰 Finance | "Invoice this week's starts" · "Who owes us money?" · "Calculate commissions" · "Revenue forecast" |
| 📊 Reporting | "Morning briefing" · "Weekly dashboard" · "Clean up the database" |
| ⚙️ Your team | "Add a new job" · "Show me what you've learned" · "Change my budget" |

## How it keeps you in control

- **It never spends credits without asking.** Before any paid search (Apify, Apollo, Clay) it shows the cost, recommends an amount and waits for your OK. Every run has a hard cap, and monthly budgets are enforced.
- **You approve what goes out.** Outreach and client emails are shown as one batch: send all, edit, or skip. After that the team sends them itself. Routine reminders can go automatically if you choose that in setup.
- **You make the hiring decisions.** Every score shows its evidence from the CV. The team recommends and you decide. Protected characteristics are never used.
- **Your LinkedIn account is never touched.** Candidate data comes from Apify scrapers that don't use your login.
- **It learns.** Give a 👎 and it asks what went wrong and what you'd have done instead. It saves that as a rule and doesn't repeat the mistake. Say **"show me what you've learned"** to review or undo any rule.

## Where your data lives

- **Candidate records** go in your CRM: your ATS, an Airtable or Google Sheet that the team builds for you, or plain files.
- **The team's memory** is a folder called **`AI Recruiting Team`** in your working folder. It holds your agency profile, notes, learned rules and logs, as files you can open any time.

## Components (for the technically curious)

- **33 skills**: Front Desk (5), Sourcing (5), Screening (4), Submissions (2), Interviews (4), Offer and Close (3), Placement Care (2), Staffing Ops (3), Finance (2), Data and Reporting (3)
- **9 department agents** for large batch jobs
- **Shared rules** (copied into `_system/` at setup): operating rules, data model, guardrails, writing style, credit guard, learning loop, Apify actor guide, CRM builder
- **Connectors**: see [CONNECTORS.md](CONNECTORS.md). No API keys are stored in the plugin.

---

*This is the open-source version of a paid project we built for a recruiting firm. Need help tailoring the AI Recruiting Team to your agency? Reach out at [faastgrow.com](https://faastgrow.com).*
