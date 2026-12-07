---
name: client-status-report
description: >
  Writes a short, honest weekly update for each client on their open jobs: activity, candidates at
  each stage, what's blocking progress (often the client's own feedback), what the market is
  saying, and the next steps, drafted for the recruiter's approval. Use it whenever the user says
  "client update", "weekly report for Acme", "status report", "update Dana on the search", "what
  should I tell the client", "send clients their Friday updates", or a shortlist has been waiting
  on the client for a week.
metadata:
  version: "1.0.0"
  department: interviews
---

# Client Status Report

Clients who hear from the agency every week stay engaged and give feedback faster. Clients who hear nothing assume nothing is happening. A good update takes the client 60 seconds to read, shows real work, and asks for the one thing that would move the search forward.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. Read `agency-profile.md`, `connections.md`, `playbook/lessons/client-status-report.md` and `playbook/lessons/client-<slug>.md` (format and frequency preferences live here).
2. **Which clients?** If the user named one, use it. "Send the Friday updates" means every client with an open job and any activity or waiting candidates since the last update. Skip jobs `on_hold`, and mention them in one line.
3. Read each job's brief, its pipeline rows, the activity log since the last update (`reports/client-updates/<client-slug>-<date>.md`, or the last 7 days), and any recorded feedback.

## Build each update

Use only real numbers from the pipeline and activity log. Keep it short and scannable:

```
Subject: Senior Data Engineer: update, w/e 11 Dec

Hi Dana,

This week: approached 24 people, 6 interested, 3 screened.
With you: Nina Park (submitted 4 Dec) and Omar Haddad (submitted 4 Dec). Your feedback is the
one thing holding these up. Nina is in final round elsewhere next week.
Coming next: 2 more candidates screened, likely with you by Wednesday.
What we're hearing: most strong candidates expect $180k+; two declined because of the 3 office days.

Could you share thoughts on Nina and Omar by Monday? A 10-minute call works too.

Maya
```

Rules:
- **Lead with what the client must do**, if anything (feedback, interview slots, a decision on a trimmed requirement).
- **Market feedback** is gold, but use only what was actually recorded: reasons candidates declined, salary expectations heard, competing offers. Put it neutrally. It's how the brief gets fixed.
- **Candidate details:** names and stages only for people already submitted to this client (consent covers that). Never mention people who haven't been submitted, beyond counts.
- **Honest when it's slow:** "A quiet week: 8 approached, 1 interested. The niche is tight; worth widening to remote?" Never inflate activity.
- Respect client preferences from lessons (a call instead of an email, a table, every two weeks).

## Approval and sending

Show all the updates in one batch: "4 client updates ready. Send all / edit / skip?" Client messages always need the recruiter's approval unless a client lesson says the weekly update is routine. Send via the connected email, otherwise drafts or `outbox/` (and remember: drafted isn't sent).

## Save

- `reports/client-updates/<client-slug>-<date>.md`: exactly what was sent.
- `activity-log.csv`: one line per update.
- Pipeline: set `next_action` "Feedback due from <client>" on waiting candidates, due on the date asked for. `interview-feedback` chases it if it doesn't come.

## The one ask

The batch approval is the ask. If it's the first time, add one line: "Want these every Friday? I'll have them ready at your Friday briefing."

If the user edits the updates ("Dana hates long emails", "always include the salary data"), save it as a client lesson per `_system/learning-loop.md`.

## Big batches

For updates to several clients at once, hand the data-gathering and drafts to the **interview-coordinator**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
