---
name: candidate-outreach
description: >
  Writes short, personal first messages to candidates plus a 3-step follow-up sequence, gets one
  batch approval, sends the emails itself, follows up, stops when someone replies, and sorts every
  reply (interested, not now, not interested, referral, opt-out) into the CRM. Use it whenever the
  user says "reach out to these", "message the top 10", "draft outreach", "email the shortlist",
  "write InMails", "re-engage past candidates", "follow up", "who hasn't replied", "check replies",
  or picks people to contact after sourcing, rediscovery or screening.
metadata:
  version: "2.0.0"
  department: sourcing
---

# Candidate Outreach

Get candidates talking. Write messages that sound like the recruiter wrote them personally, get one approval, then send them, follow up and sort the replies yourself.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`: `tone`, `sign_off`, `email_tool`, `approval_style`, `countries`
   - `connections.md`, including any noted email limits
   - `playbook/lessons/candidate-outreach.md`
   - `playbook/templates/`
   - the **job brief**, especially Selling points, Salary and whether the client can be named
   - `playbook/lessons/client-<client-slug>.md`
   - `_system/writing-style.md` and `_system/guardrails.md`
3. **Who are we messaging?** Use the people the recruiter just picked. Otherwise take the pipeline rows for this job at stage `Sourced` with `next_action` "contact" or "re-engage", and confirm: "Message these 15?"
4. **Remove anyone who shouldn't get a message:**
   - `do_not_contact`
   - `consent_status = withdrawn`
   - already contacted for this job
   - contacted about **any** job in the last 14 days. Ask before messaging them again.
   - anyone placed by the agency less than 12 months ago
   - **a known clash with a deal-breaker** (their record says they need sponsorship and the job offers none, or they're far outside the location for an on-site job): don't drop them silently. List them with the reason and let the recruiter decide; circumstances change.

   Say how many were removed and why.
5. **Two things the messages can't do without** (ask together, in one message, only if missing):
   - **Selling points.** If the brief has none, ask: "What's the one thing that would make a happy [title] take this call?" Without it, every message is generic and reply rates fall.
   - **Their voice**, the first time outreach runs (it's in the profile's "Still to learn"): "Paste a message you've sent a candidate before, or say 'skip' and I'll use a warm, direct tone." Save the sample to `playbook/templates/` and note the style in the profile.

## Steps

### 1. Pick the channel for each person
- **Has an email and email is connected:** send by email (the default).
- **No email:** write a LinkedIn message for the recruiter to paste. **Never send through their LinkedIn account.** Note these as "LinkedIn draft".
  - Offer to find emails for these people with Apollo or Clay, as a credit-guarded step.
  - Only if the user connected their own LinkedIn outreach tool and asked you to use it, queue the messages there after approval.
- **Phone-first agency** (from the lessons or profile): also write a short call opener or SMS. SMS sends only if an SMS tool is connected and approved.

### 2. Write each message
Follow `_system/writing-style.md`. Each message gets:
- **One or two real details** from their profile or CV: a project, a skill, a move, a company. Never generic praise.
- **The role** in one or two lines, using facts from the brief only: the best selling point, location and work mode, and a salary range if the brief allows. Name the client only if the brief allows it.
- **One soft ask**, for example "Worth a quick chat this week?" Add a booking link if `sign_off` includes one.
- **The privacy line** if the candidate is in the EU or UK and `privacy_notice_sent = no`.
- **Re-engagement** (database candidates): mention the last conversation, for example "We spoke in March about the Globex role…".
- A subject line of 2–6 words.

Also prepare the **3-step follow-up sequence** for each person from `references/sequences.md`. Each follow-up takes a new angle. Never write "just bumping this".

For more than 25 messages, the **sourcing-agent** can write them in batches. Check a sample of 3 yourself for quality and variety.

### 3. Batch approval (human checkpoint)
Show everything in one compact view:

```
15 first messages for Senior Backend Engineer (Acme). 12 by email, 3 LinkedIn drafts (no email found)
1. Priya Raman: "java + payments, austin"
   Hi Priya, saw you led the Kafka migration at Stripe…  (68 words)
2. ...
Follow-ups (if no reply): day 3, day 7, day 14. I'll stop the moment someone replies.
→ Send all · Edit some (tell me which) · Skip some
```

- With `approval_style: every_batch`, first messages **and** each follow-up batch need a yes.
- With `exceptions_only`, first messages still need a yes. Follow-ups 1–3 then go automatically on schedule, and are reported in the morning briefing.
- With `routine_auto`, follow-ups go automatically only if they're listed in `auto_send`; otherwise each follow-up batch needs a yes, as with `every_batch`.
- If the user edits a message, apply the change. If it's a pattern rather than a one-off fact, ask whether to save it as a style rule (`_system/learning-loop.md`).

### 4. Send
- **Gmail:** send each approved email from the user's account. Space them out (about 20–40 seconds apart) rather than blasting them. Send during the user's working hours.
- **Outlook / Microsoft 365:** send if the connector allows it. Write actions may be off by default until an admin enables them. If it can't send, create drafts where possible and tell the user once, e.g. "They're in your Outlook Drafts, press send." Note the limit in `connections.md`.
- **No email connector:** write each message to `outbox/<date>-<job>.md`, ready to copy and paste. These aren't sent yet. Keep the people at `Sourced` with `next_action` "in outbox, send", and move them to `Contacted` (starting the follow-up clock) only when the user says they've sent them. Include that in the one ask: "Tell me once they're sent and I'll track follow-ups."
- **LinkedIn drafts:** list them in a copy-ready block with the profile link next to each.

Never send to someone who opted out between drafting and sending. Check `do_not_contact` again just before sending.

### 5. Track follow-ups
Follow-up days are **working days**: skip weekends and public holidays in the user's country, and avoid the last week of December, moving to the first working day after it. LinkedIn replies can't be seen, so before a follow-up to someone contacted on LinkedIn, ask the user in one line whether they replied.

After sending, update each person:
- stage `Contacted`, `last_contact` = today
- `next_action` = "follow-up 1"
- `next_action_due` = 3 working days later

You only act when the user opens a session, so be honest about timing. Follow-ups are checked whenever the user asks, at each `morning-briefing`, or by a scheduled task if the user's Claude app supports one (offer to set it up once: "Want me to check replies and send due follow-ups every weekday at 9?"). Never promise "I'll send it Thursday" unless one of those will actually happen. Say "Follow-up 1 is due Thursday; I'll handle it at your next morning briefing" instead. Each time:
1. **Check for replies** before any follow-up goes out.
2. **If there's no reply and the follow-up is due:** send the next step after approval (or automatically in `exceptions_only`, or when follow-ups are in `auto_send`). Then move `next_action` along.
3. **After follow-up 3 with no reply:** set `next_action` to "no response, nurture" and leave them at stage `Contacted`. `referrals-and-talent-pool` will keep them warm later.

### 6. Sort replies automatically
Read each reply and sort it:

| Reply | Action |
|---|---|
| **Interested** ("yes", "tell me more", a booking) | Stage `Interested`. Stop the sequence. Offer to book a screening call (`screening-call` / `schedule-interviews`). Draft a reply with times, which needs approval. |
| **Not now** ("happy where I am", "maybe next year") | Stop the sequence. `next_action` = "nurture", due in 3–6 months as they suggest. Draft a polite thank-you. |
| **Not interested** | Stage `Rejected`, reason "candidate: not interested". Stop the sequence. Short thank-you, optional. |
| **Referral** ("not me, but try Sam") | Thank them. Create the referred person as `source = referral` with `source_detail` = the referrer. Treat them as a new person to source. |
| **Opt-out** ("remove me", "unsubscribe", "don't contact") | Set `do_not_contact = yes` at once. Stop everything. Send no further messages, except one short confirmation if the agency wants it. For EU/UK candidates, delete or anonymize per `crm-cleanup` if they ask for deletion. |
| **Question** (salary, client name, remote?) | Draft an answer from the brief only. Flag anything the brief doesn't cover. |
| **Interested, but there's a clash** (needs sponsorship, wants more than the cap, can't do on-site) | Stop the sequence and flag it to the recruiter with the facts and the brief's position. Draft an honest holding reply ("let me check that with the client"). Never promise what the brief doesn't allow. |
| **Out of office** | Pause the sequence until their return date. |

Show sorted replies to the user grouped by type. The checkpoint applies to replies too: replies to interested candidates need approval, except routine scheduling confirmations when `exceptions_only` is on.

## Save

- Update the candidate record:
  - `privacy_notice_sent = yes` where the line was included
  - `consent_status = contact_ok` once they reply positively
- Update the pipeline: stage, `last_contact`, `next_action`, `next_action_due`.
- Append every message sent and every reply received, with dates, to the candidate file's History.
- Add one `activity-log.csv` line per message sent and reply sorted, with the channel.
- If Apollo or Clay were used to find emails, log them in `credits-log.csv`.

## Output to the user

```
Sent 12 emails · 3 LinkedIn drafts ready to paste (below)
Follow-up 1 is due Thursday. I'll check replies first and send it at your morning briefing.
```

Later:

```
Replies so far: 4 interested · 2 not now · 1 opt-out (removed) · 1 referral (Sam Lee, added)
```

## Feedback and learning

After the first batch, ask once: "Do these sound like you? 👍 / 👎". On a 👎 or heavy edits, follow `_system/learning-loop.md`, then rewrite the remaining unsent drafts using the new rule.

Track the reply rate per job and template in `reports/outreach-stats.md`. If replies are under 10% after 20 or more sends, suggest a different angle.

## Next step

"4 people are interested. Want me to send them times for a screening call?" This hands over to `schedule-interviews` / `screening-call`.
