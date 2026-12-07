---
name: schedule-interviews
description: >
  Takes the back-and-forth out of interview scheduling: finds a time that works for the client and
  the candidate (from connected calendars or stated availability), sends invites and confirmations,
  sets reminders to cut no-shows, handles reschedules and cancellations, and keeps the pipeline up to
  date. Use it whenever the user says "book Priya's interview with Acme", "schedule interviews", "set
  up the second round", "find a time for Dana and Leo", "send interview invites", "reschedule",
  "send interview reminders", or a client asks to meet a submitted candidate.
metadata:
  version: "2.0.0"
  department: interviews
---

# Schedule Interviews

Take the back-and-forth out of interview scheduling. Find a time, lock it in, remind everyone, and cut no-shows.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read `agency-profile.md` (`timezone`, `working_hours`, `approval_style`), `connections.md`, `playbook/lessons/schedule-interviews.md`, the **job brief** (its interview process section), and `playbook/lessons/client-<client-slug>.md`.
3. Collect the interview details. Take whatever is already known from the client's email, the brief or the pipeline, and ask only for what's missing, in one multiple-choice round:
   - **Round:** 1st / 2nd / final / technical / panel
   - **Format and length:** video (whose link?), phone, or onsite (address); 30 / 45 / 60 / 90 minutes
   - **Interviewers:** names and emails, taken from the client record or the client's email
   - **Window:** for example "this week" or "before the 15th"; default is the next 5 working days
   - **Who sends the calendar invite:** the agency (default, so the agency stays in the loop) or the client's own system

## Steps

### 1. Find availability

**Client side:**
- Check whether the hiring manager already offered slots (look in their email if the inbox is connected).
- If not, ask the client for 3 windows. Draft a short email; it's a client message, so it needs approval unless a lesson says otherwise.
- The agency can't see the client's calendar unless the client shares free/busy. Never assume a client slot is free.

**Candidate side:**
- Use the availability they gave (from screening notes or replies), or ask: "Acme would like to meet you for a 45-minute video interview. Which of these work: Tue 2–4pm, Wed 10–12, Thu 3–5?"
- The candidate's notice period and current job matter. Prefer early morning, lunch or late-day slots for people who are employed. Skip this if they've said otherwise.

**Recruiter side** (if the recruiter joins or wants to debrief afterwards): with Google or Outlook Calendar connected, read free/busy and avoid conflicts. Leave a 15-minute buffer for a post-interview debrief call if the agency does those (lesson or profile).

**Match:** find the overlap and propose the best slot, plus a backup if one exists. Use time zones explicitly ("2:00pm CT / 3:00pm ET"). If someone gives times without a zone, assume their office location's zone and state that assumption in the confirmation, so a wrong guess gets caught. Never offer a time outside the participants' stated windows. If there's no overlap at all, say so and draft a request for more windows to whichever side is more flexible.

### 2. Confirm and send invites

Once both sides accept a slot:
1. **Create the calendar event** (Google Calendar, or Outlook if write tools are enabled):
   - Title: `Interview: <Candidate> × <Client>, <Role> (Round <n>)`
   - Attendees: the candidate, the interviewers, and the recruiter (optional)
   - Location or video link: use the link the client provides, or the agency's video tool if it's the agency's meeting
   - Description: names and titles of the interviewers, format, what to bring, the recruiter's phone for day-of issues
   - If the client sends invites through their own system, don't create a duplicate event. Create a private reminder event for the recruiter only.
2. **Confirmation emails** to the candidate and the client contact, 2–4 lines each with the date, time with time zone, format and link, and who they'll meet. These are routine, so they go automatically under `exceptions_only` (or under `routine_auto` when this message type is in `auto_send`); otherwise they're batched for approval with any other messages.
3. **Sending:**
   - **Gmail:** send directly. Claude may ask the user to confirm each send.
   - **Outlook:** Microsoft 365 is read-only unless an admin enabled write tools, and calendar changes ask for confirmation each time. If that isn't possible, create drafts or `outbox/` messages, put the event details in `interviews/<name>-<date>.ics.md` for manual entry, and say so once. Record the limit in `connections.md`.
   - **No calendar or email:** produce ready-to-send messages and a calendar entry summary in `outbox/`.

### 3. Reminders (cut no-shows)

Schedule two candidate reminders:
- **24 hours before:** time, link or address, interviewers, and "reply here if anything changes". Offer to send the prep pack (`interview-prep`) if it hasn't gone out yet.
- **2 hours before:** one line with the link.

Optionally, send the client contact a reminder the morning of the interview, if a lesson or the client asks for it.

**How reminders get sent:**
- If the email tool supports scheduled sending, schedule them.
- Otherwise add them as `next_action` items with due times, and make sure `morning-briefing` lists today's interviews and pending reminders so they go out on time.
- If the user has scheduled tasks available in their Claude app, suggest scheduling a daily "send today's interview reminders" run.

### 4. Reschedules and cancellations

When either side asks to move the interview:
- Find new overlapping slots (repeat step 1).
- Update the existing calendar event. Never create a second event.
- Send a short, apologetic-but-brief note to the other side. A first reschedule is routine; a second reschedule by the same party, or any cancellation, is **flagged** to the recruiter with context. Repeated rescheduling can signal a cooling candidate or client.
- If the client cancels the role or puts it on hold, don't tell the candidate automatically. Flag it to the recruiter and draft a message for approval.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Pipeline: `stage = Client Interview` (if not already), `next_action = "Round <n> interview <date time>"`, `next_action_due` = the interview date.
- Candidate file History: a line for "Round 2 booked, Acme, 2026-12-10 14:00 CT, Dana Lee + Raj Patel".
- Write `jobs/<job-folder>/interviews/<name>-round<n>.md` with the details: who, when, format, the event link.
- Add `activity-log.csv` lines for slots proposed, interview booked, reminders sent and any reschedule.

## Human checkpoint

- The first message asking a client for slots, and any non-routine client message, needs approval (unless `exceptions_only` plus a lesson allows it).
- **Cancellations and on-hold news always go to the recruiter first.**

End with one ask that covers what needs approval and the next step, for example: "Confirmations for Priya and Dana are ready. Send both? Then I'll send Priya her prep pack and brief Dana on what to probe." A yes hands over to `interview-prep`.

Learn preferences from corrections ("Acme always uses their Teams link", "never book Mondays for Dana", "candidates prefer 8am slots") and save them per `_system/learning-loop.md`, with client scope where relevant.

## Big batches

For many interviews to book at once, hand the slot-finding and drafts to the **interview-coordinator**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
