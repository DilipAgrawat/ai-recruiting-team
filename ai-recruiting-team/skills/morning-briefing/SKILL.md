---
name: morning-briefing
description: >
  Gives the founder a one-screen daily briefing of the whole recruiting operation (pipeline, replies,
  today's calendar, placements, invoices, contractors, budgets): what needs them today, what moved,
  what's stuck. It also prepares every routine message that has fallen due (follow-ups, chasers,
  reminders) in one batch, then handles the top items on a yes. Use it whenever the user says "morning
  briefing", "good morning", "what's on today", "what should I do today", "daily update", "what needs
  me", "what's stuck", "catch me up", or starts a new day of work.
metadata:
  version: "2.0.0"
  department: data-and-reporting
---

# Morning Briefing

Give the founder a one-screen picture of the business every morning, then get straight to work on it. This is the habit that makes the team feel like a real employee.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup, or the demo if they're just exploring.
2. Read `agency-profile.md` (`timezone`, `team`, `business_model`, `budgets`), `connections.md`, and `playbook/lessons/morning-briefing.md`.
3. Find the last briefing in `briefings/`. "Since last briefing" means since that file's date. If there isn't one, use the last 24 hours, or the last business day on a Monday.
4. **No questions.** A briefing should just appear. The only exception is a team with several recruiters, where you ask once whether the briefing is for everyone or one person. Save the answer as a lesson.

## Gather (silently, in parallel where possible)

| Source | What to pull |
|---|---|
| Pipeline (CRM or `pipeline.csv`) | Stage changes since the last briefing; `next_action_due` ≤ today; active candidates with **no next action at all**; candidates with no stage change in **7+ days** who aren't Rejected, Withdrawn, Started or Guarantee Complete; offers pending |
| Email (if connected) | Unread replies from candidates and clients since the last briefing, sorted into interested / question / not interested / feedback / other. Match each to the candidate or job |
| Calendar (if connected) | Today's and tomorrow's interviews and calls, with the candidate and client. Without a calendar, take them from the pipeline (Interview stages, next actions) and `jobs/*/interviews/` files |
| Placements | Starts this week; check-ins due (pre-start and post-start); guarantee periods ending within 14 days; invoices to send today; overdue invoices (placements and, for contract/temp, the invoices table) |
| Contractors (if `business_model` includes contract) | Missing timesheets; assignments ending within 14 days; compliance items expiring within 30 days |
| `credits-log.csv` + budgets | Month-to-date spend per paid tool; flag 80% or more |
| `activity-log.csv` | What the AI team did since the last briefing (for the "done for you" line) |
| **Routine messages now due** | Other skills rely on the briefing to send their scheduled messages, because nothing runs while the app is closed. Collect everything now due: outreach follow-ups (`candidate-outreach`), interview reminders, reference and paperwork chases, timesheet chasers, compliance reminders, check-ins, payment reminders. Prepare them as drafts. |

If a source isn't connected, skip it silently and note it in one line at the bottom ("Connect your calendar and I'll add today's interviews here"). Mention each missing source at most once a week. Never invent data.

## Build the briefing

Keep it to one screen. Put the most important things first. Use the user's first name.

```
Good morning, Dana ☀️ Sunday 6 Dec

🔥 NEEDS YOU TODAY (3)
1. Acme hasn't given feedback on Priya (interviewed Tue). She has another offer Friday. Chase drafted.
2. Offer for Marcus at Brightline expires tomorrow; he hasn't replied.
3. INV-0009 (Brightline, $16,400) is 12 days overdue.

📅 TODAY
• 11:00 Screening call: Lena Ortiz (Data Engineer)
• 14:30 Acme 2nd round: Priya Raman

✅ MOVED SINCE YESTERDAY
• 3 new replies: 2 interested (Senior Backend), 1 not now
• Jamal → Client Interview at Acme
• 12 new applicants screened overnight (2 Strong)

⏳ STUCK (no movement 7+ days)
• 4 candidates on Data Engineer at Brightline: client hasn't reviewed the shortlist

🌱 PLACEMENTS & MONEY
• Kofi starts Monday at Acme: pre-start check-in due today
• 1 overdue invoice ($16,400) · $19,000 to invoice when Kofi starts

🏗️ CONTRACTORS
• Ravi's timesheet for last week is missing · Mei's AWS cert expires in 20 days

💳 Budget: Apify $11 of $30 · Apollo 310 of 1,000 credits

📨 READY TO SEND (7 routine messages now due): 4 outreach follow-ups · 2 interview reminders · 1 timesheet chaser

Done since your last briefing: screened 12 applicants, sent 4 approved follow-ups.

Want me to handle the first 3, and send the 7 routine messages?
```

Rules:
- **"Needs you today"** has at most 5 items, ranked by money × urgency: offers and deadlines, then client feedback blocking a candidate, then overdue money, then everything else. For each item, say what's already prepared ("chase drafted").
- Leave out empty sections; don't print "none".
- Name real people and real numbers from the data. No filler.

## "Want me to handle the first 3?"

On yes (or "do 1 and 3", or "all"), run the items in order using the right department skill:
- feedback chase → `interview-feedback`
- offer follow-up → `offer-and-close`
- overdue invoice → `invoicing-and-collections`
- check-in → `placement-aftercare`
- timesheet → `timesheets`
- compliance → `compliance-tracker`
- replies → `candidate-outreach` / `candidate-updates`
- stuck shortlist → `client-status-report`

Their yes is the approval for the routine messages and anything already shown in the briefing: send them (or, with no email connected, put them in `outbox/` ready to copy), and don't ask again. New messages the user hasn't seen yet, such as a client chase written just now, go into **one** batch ("Here are the 3 messages, send all / edit / skip?"). Under `exceptions_only`, routine messages go out without asking (under `routine_auto`, only the types listed in `auto_send`); list them as sent. Report each item as ✅ when done.

Some items can't be handled with a yes, because they need the user's decision or knowledge ("send Ravi the no, or check with the hiring manager first?"). Mark those in the briefing as "needs your call", and don't count them among what a yes will handle.

## Save and share

- Save the briefing as `briefings/<YYYY-MM-DD>.md`. That file becomes the "since last briefing" marker.
- Every draft the briefing mentions goes in `outbox/` (or the email drafts folder) with its full text, marked "drafted", so tomorrow's briefing can find it. A summary in the activity log isn't enough.
- If chat (Slack or Teams) is connected and the user asked for it, post a short version to the channel they chose. Store the channel as a lesson. Never post candidate contact details or salaries to a shared channel; use first names and stages only.
- **Scheduling:** if the user's Claude app supports scheduled tasks, offer once: "Want me to prepare this automatically every weekday at 8am?" If not, tell them to just say "morning briefing" each day. Only say "done overnight" if a scheduled run actually did the work; otherwise say "since your last briefing".

## Feedback and learning

Ask "Was this briefing useful? 👍 / 👎" **once a week at most**, not every day. Lessons to save per `_system/learning-loop.md`:
- sections they don't care about ("never show contractors")
- the right length
- the order of priorities
- per-recruiter versions

## Next step

The "Want me to handle the first 3?" line is the next step. If they decline, offer: "Or say 'weekly dashboard' for the numbers."

## Big batches

When there's a lot to gather (a big pipeline, several connected tools), hand the sweep to the **ops-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
