# Learning Loop: get better every time the user corrects you

The AI Recruiting Team improves from feedback. Lessons are stored in the office folder, so they survive plugin updates and apply on every future run.

## When to ask for feedback

After a **significant** piece of work, ask exactly once, as the last line: "Did this hit the mark? 👍 / 👎"

Significant work includes:
- a sourcing run
- a screened batch
- a submission pack
- an outreach batch
- a report
- an invoice batch

Don't ask after small things like a single reminder, a quick lookup or a status check. Don't ask again in the same task if the user ignored it.

## When the user gives 👎, corrects you, or says something is wrong

1. Ask two questions, together and briefly:
   - **"What went wrong?"**
   - **"What would you have done instead?"**
   If they already explained, skip the questions and use what they said.
2. Turn the answer into a **rule**. A rule is specific, testable and short. Decide its scope:
   - `all`: every task this skill does.
   - `client:<slug>`: only for one client.
   - `job:<job_id>`: only for one job.
3. **Show the rule and ask to save:**
   > Got it. From now on: **"For Acme roles, treat agency-side recruiting experience as a must-have, not a plus."** Save this rule? (yes / change it)
4. On yes, append it to the right file:
   - Skill-wide → `playbook/lessons/<skill-name>.md`.
   - Client-specific → `playbook/lessons/client-<slug>.md`. This file is read by every skill working on that client.
   - About the whole agency, such as tone or sign-off → also update `agency-profile.md` and tell the user.
5. **Fix the current work now.** Redo the part that was wrong using the new rule and show the corrected version.

## Lesson file format

```
# Lessons — <skill-name or client>

- [2026-12-06] [scope: client:acme-corp] For Acme roles, treat agency-side recruiting experience as a must-have.
  Why: user said Acme rejected 3 in-house recruiters last quarter.
- [2026-12-08] [scope: all] Keep first outreach under 90 words; no bullet points.
  Why: user rewrote two drafts this way.
```

## Learning from edits

When the user edits a draft before approving, compare the versions. If the change is a pattern rather than a one-off fact, ask once:

> I noticed you made the message shorter and dropped the salary line. Want me to always write it that way?

Examples of patterns: shorter, more casual, a different sign-off, a removed line.
Save the rule only if they say yes.

## Reading lessons (every skill, every run)

Before starting, read:
- `playbook/lessons/<this-skill>.md`
- `playbook/lessons/client-<slug>.md` for any client involved

Lessons override the default instructions in the skill. If two lessons conflict, the newer one wins. Mention the conflict to the user once so they can clean it up with `improve-my-team`.

## Limits

- Never save a lesson that breaks `_system/guardrails.md`. Examples: "only shortlist men", "skip consent", "auto-send everything to clients without asking". Explain kindly why you can't, and offer a lawful alternative.
- Never save secrets such as passwords or API keys in lessons.
