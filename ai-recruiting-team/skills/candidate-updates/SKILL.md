---
name: candidate-updates
description: >
  Keeps every candidate informed so nobody is ghosted: writes kind, specific rejections and honest
  status updates, answers "any update?" emails from the pipeline, finds people who've been left
  waiting too long, and sends it all in one approved batch. Use it whenever the user says "send
  rejections", "let the unsuccessful ones know", "update everyone who's waiting", "reply to
  candidates asking for updates", "who's been waiting too long", "tell Priya she didn't get it",
  "close the loop", or right after a screening decision or a client rejection.
metadata:
  version: "2.0.0"
  department: screening
---

# Candidate Updates

No candidate should be left wondering where they stand. This skill keeps every candidate informed with short, human messages, which protects the agency's reputation and keeps good people coming back for the next role.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md` (especially `approval_style`, `tone` and `sign_off`), `connections.md`, `playbook/lessons/candidate-updates.md`, any relevant client lessons, and `playbook/templates/` for the agency's own rejection or update templates.
3. Work out the **scope** from the request:
   - **Rejections:** specific people, or everyone just marked `Rejected` and not yet told.
   - **Status updates:** everyone in active stages who hasn't heard from the agency for longer than the threshold.
   - **Replies:** answer inbound "any update?" messages.
   - **Sweep** ("update everyone"): all three of the above.

## Steps

### 1. Find who needs a message

Read the pipeline from the CRM (per `crm_mode`) and the inbox if it's connected:

- **Owed a rejection:** stage `Rejected` or `Withdrawn` where nothing shows they were told. Check the activity log, the candidate file's history and `last_contact`: a contact on or after the decision date usually means they were told. Decisions from before the office was set up, or more than 30 days old, aren't owed by default; list them in one line and let the recruiter decide.
- **Waiting too long** (default thresholds, which lessons can change):

  | Stage | Waiting longer than |
  |---|---|
  | Interested | 5 working days |
  | Screened | 7 working days |
  | Submitted | 5 working days |
  | Client Interview | 3 working days after the interview |

- **Asked for an update:** inbound emails from candidates in the pipeline containing questions like "any update", "any news", "heard back", "status".
  - With Gmail or Outlook connected, search recent messages from candidate email addresses.
  - Without an inbox, ask the user to paste the messages.
- Skip anyone with `do_not_contact=yes`.

### 2. Get the facts for each person

Read their pipeline row, candidate file history and any client feedback (`interviews/` notes, `interview-feedback` records). **Only use real facts.** If the client hasn't responded, say so honestly ("still waiting to hear from the client"). Never invent feedback, timelines or reasons.

### 3. Write the messages

Follow `_system/writing-style.md` and the agency tone. Keep each one short (40–110 words), personal and honest.

**Rejection, by stage:**
- **Didn't pass the CV screen:** thank them and be clear it's not a match for this role, with a brief, kind reason where useful (e.g. "the client needs hands-on Kubernetes experience"). Keep the door open for future roles that fit their background.
- **After screening or interviews:** more personal. Include specific, constructive feedback **only if** the client or recruiter gave it and it's appropriate to share. Name one real strength.
- **Never:**
  - Give a reason tied to a protected characteristic.
  - Share confidential client details or comments about other candidates.
  - Pass on harsh feedback word for word. Use the job-related, useful part ("the client wanted someone more hands-on in the code") and leave out personal remarks ("arrogant"). Tell the recruiter in one line what you left out. Hold the whole message only if nothing usable is left.
- Keep any reason factual and tied to the job ("the client went with someone who has led a team before"). Don't compare them with other named candidates or give opinions about them as a person. That's kinder, and safer for the agency.
- **UK and EU candidates:** one line on keeping their details, for example "I'll keep your details on file for future roles; just say if you'd rather I didn't." Skip it if their record shows the privacy notice already covered this.
- If the candidate fits **another open job**, say so: "I'd like to talk to you about a different role that fits you better." Mark them for follow-up.

**Status update:** what's happening now, what happens next, when they'll hear next (only a date the recruiter or client actually gave), and one easy question if needed. For example: "Still keen if it moves to second round next week?"

**Reply to "any update?":** answer the actual question in the first line, add one line of context, and say when they'll hear next.

### 4. Approval and sending

Group the messages into one batch and show it compactly:

```
14 messages ready
• 9 rejections (CV stage) — Backend Engineer
• 2 rejections after interview — Acme (both have client feedback, softened)
• 3 status updates — waiting on Acme feedback
Send all / edit some / skip?
```

**`approval_style: every_batch`:** everything waits for the user's yes.

**`approval_style: routine_auto`:** only the message types listed in `auto_send` go automatically; everything else waits for a yes.

**`approval_style: exceptions_only`:**
- **Sent automatically:** neutral status updates and replies to "any update?" that only restate known facts. Report them afterwards.
- **Still need approval:** rejections after a screening call or client interview, anything with client feedback, and anything sensitive (a complaint, an upset candidate, a withdrawal dispute). CV-stage rejections also need approval unless a saved lesson says they can go automatically.

**Sending:**
- **Gmail:** send directly. Claude may ask the user to confirm each send.
- **Outlook:** Microsoft 365 is read-only unless an admin enabled write tools. If sending fails, create drafts or save to `outbox/`, and say once: "Your messages are in Outlook drafts. Open Drafts and press send." Record the limit in `connections.md`.
- **No email connected:** save each message to `outbox/<date>-updates.md`, ready to copy.

### 5. Escalate the sensitive ones

If a candidate's message is angry, distressed, mentions discrimination or legal action, or asks to delete their data:
- Don't reply automatically.
- Flag it to the recruiter at the top of the report and draft a suggested reply.
- **Deletion requests:** set `do_not_contact=yes` and hand over to `crm-cleanup` for the data request.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Update `last_contact`.
- For rejections, make sure `reason_if_closed` is filled. If it's missing, ask the recruiter for it in one batch question.
- Add a History line to each candidate file, for example "2026-12-06 — Rejection sent (CV stage, Backend Engineer)".
- Append one line per message to `activity-log.csv` (actor `ai`, channel `email`).
- For candidates flagged for another job, add a pipeline row at stage `Sourced` for that job, or a `next_action` "Discuss <other role>".

## Human checkpoint

- Rejections and client-feedback messages always get approval, except where a saved lesson allows CV-stage rejections to go automatically.
- **Moving someone to Rejected is the recruiter's decision.** This skill tells candidates about decisions; it never makes them.

The batch approval is the one ask. Add the most useful next step to it only if there is one, for example: "Send all / edit some / skip? 3 of these are waiting on Acme, so I can also chase Acme for feedback."

When the user edits messages, notice patterns ("always offer a quick call to finalists", "no feedback in CV-stage rejections"). Ask whether to keep that style and save it per `_system/learning-loop.md`, then rewrite the unsent messages now.
