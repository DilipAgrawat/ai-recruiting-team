---
name: improve-my-team
description: >
  The control panel for everything the AI Recruiting Team has learned from feedback: lists the rules
  by department, and adds, edits, removes, undoes or resets them so the same mistake isn't repeated.
  Use it whenever the user says "show me what you've learned", "what rules do you follow", "improve
  my team", "that was wrong", "you keep doing X", "stop doing X", "always do X", "undo the last
  rule", "delete that rule", "forget that" or "reset what you learned".
metadata:
  version: "2.0.1"
  department: front-desk
---

# Improve My Team

This is the control panel for everything the team has learned. The user can see, change, add or undo any rule, in plain English.

## Before you start

Follow `AI Recruiting Team/_system/operating-rules.md` and `_system/learning-loop.md`. Read every file in `playbook/lessons/`.

## What the user can do

### "Show me what you've learned"
List the rules grouped by department, newest first, numbered so they can refer to them:

```
Here's what I've learned so far (9 rules):

✅ SCREEN
 1. [Acme only] Agency-side recruiting experience is a must-have. (Dec 6)
 2. [All] Penalize 3+ jobs in 3 years, but always say why. (Dec 8)
🔎 FIND CANDIDATES
 3. [All] Keep first messages under 90 words, no bullet points. (Dec 8)
 ...
Want to change, remove or add anything?
```

Use the menu headings from `recruiting-desk` (outreach and sourcing rules go under FIND CANDIDATES, screening under SCREEN, and so on). A client-specific rule goes under the heading of what it changes, tagged `[<Client> only]`.

### "That was wrong" / "You keep doing X" (without a specific task open)
Run the learning loop:
1. Ask "What went wrong?" and "What would you have done instead?" Skip anything they already said.
2. Work out which skill or department it belongs to. If it's unclear, ask with options.
3. Write the rule, show it, and ask to save it with the right scope (all / client / job).
4. If there's recent work it affects (e.g. today's shortlist), offer to redo it now.

### "Always do X" / "Stop doing X"
Their instruction is the yes: save it straight away, show it back in one line, and say which departments will follow it. If it applies agency-wide, such as tone or sign-off, also update `agency-profile.md`.

### Edit, remove, undo
- "Change rule 3 to 120 words": edit it in place, keep the original date, and add "(edited <date>)".
- "Delete rule 2" or "forget that": remove it and confirm.
- "Undo the last rule": remove the most recent rule from any file and show what was removed.
- "Reset everything you learned": confirm first ("This deletes all 9 rules. Sure?"), then move the lesson files to `playbook/lessons/_archive-<date>/`. They're archived, not destroyed.

### Conflicts and clean-up
If two rules contradict each other or overlap, point it out and suggest one merged rule. Never silently drop a rule.

## Guardrails

Never save a rule that breaks `_system/guardrails.md`, for example filtering on age or gender, skipping consent, sending CVs without permission, or overspending budgets without asking. Explain in one kind sentence and offer the lawful version. For example: "I can't filter by age, but I can require 5+ years of relevant experience."

## Monthly tune-up (offer once a month, from the morning briefing)

> Quick tune-up? I've learned 4 new rules this month. Want a 1-minute review?

Show only the new rules and ask whether each is still right.

## The one ask

After any change, if recent work is affected: "Got it. Want me to re-run [the affected task] with the updated rules?" If nothing is affected, ask whether there's anything else to change. If you just declined a rule and offered the lawful version, that offer is the one ask.
