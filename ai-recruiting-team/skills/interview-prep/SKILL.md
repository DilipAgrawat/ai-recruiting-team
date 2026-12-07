---
name: interview-prep
description: >
  Builds a tailored interview prep pack for the candidate (company facts, interviewers' professional
  backgrounds when available, what the round tests, likely questions with pointers to their real
  examples, logistics) and a 2-minute brief for the client's interviewer on what to probe, then sends
  both after approval. Use it whenever the user says "prep Priya for Thursday", "send a prep pack",
  "interview prep", "brief the hiring manager", "what should Dana ask", "help my candidate get ready",
  "research the interviewers", or right after an interview is booked.
metadata:
  version: "2.0.0"
  department: interviews
---

# Interview Prep

Well-prepared candidates get offers. Well-briefed interviewers make faster, better decisions. This skill builds both documents from real research, so the agency's candidates walk in ready and the client sees the agency adding value.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there is no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md`, `connections.md`, `playbook/lessons/interview-prep.md`
   - the **job brief**, including its interview process and selling points
   - `playbook/lessons/client-<client-slug>.md`
   - the candidate file (scorecard, screening notes, submission write-up, assessment)
   - the interview record in `jobs/<job-folder>/interviews/` for the round, format, interviewers and time
3. If the interview isn't booked yet, offer `schedule-interviews` first, or prep now if the user prefers.
4. **Thin or odd records:** if there's no CV or screening notes, say so at the top of your reply and ask for the CV or a few lines on their background. A short, honest pack beats a generic one. If something clashes with the brief (a location outside the work mode, no recorded consent for a submitted candidate), flag it in one line too. Put these blockers before the send question, not inside it.
5. Ask only what's missing (at most 2 questions). For example: "Do you know the interview format for round 2 (technical, case, culture)?" or "Any feedback from round 1 I should build on?"

## Steps

### 1. Research (free sources first)

- **Company:**
  - Use web search to read the client's website, product, recent news (funding, launches, leadership changes, layoffs), and mission or values page.
  - Note 3–5 facts the candidate can bring up naturally.
  - Cite where each came from.
  - **No web access?** Build the pack from the brief, the client record and the candidate file. Mark the company section "from our notes, not checked online", and suggest the candidate spend 10 minutes on the company's site and recent news. Don't fill gaps from memory as if they were current facts.
  - If the brief says the client is confidential to candidates, don't reveal anything the candidate isn't yet allowed to know.
- **Interviewers:**
  - Use what's in the client record and the brief (names and titles).
  - Public professional background is optional: a quick web search for their current role, tenure and public talks or posts.
  - Only if the user has approved paid enrichment for this: a single-profile Apify lookup (`_system/apify-actors.md`, profile details by URL, about $0.004 each), following `_system/credit-guard.md`.
  - Use **professional information only**. Never personal life, family or anything sensitive.
  - If nothing reliable is found, say "background not found" rather than guessing.
- **Role and round:** read the brief's interview process for what this round tests. Use round 1 feedback, if any, to focus round 2.

### 2. Candidate prep pack

Save to `jobs/<job-folder>/interviews/<name>-prep-round<n>.md`, and as docx or PDF if available. Keep it to 1–2 pages, practical, in the agency's voice:

```
# Interview prep: <Candidate> × <Client>, <Role> (Round <n>)
When/where: <date, time + timezone, format, link/address>  ·  Length: <…>  ·  Bring: <…>
Who you'll meet: <Name, title: 1 line of professional background each>

## The company in 60 seconds
<what they do, stage/size, 3–5 recent facts with sources>

## What this round is about
<what they'll test, based on the brief and any earlier feedback>

## Why you're a strong fit (lead with these)
• <Match 1: your evidence>  • <Match 2>  • <Match 3>

## Likely questions & how to approach them
1. <Question>. Pointer: <which real example to use, structure (situation → action → result)>
… (6–10 questions: role-specific, behavioral, and 1–2 on known gaps with an honest way to address them)

## Smart questions to ask them
• <3–4 questions based on the company research and role>

## Logistics & tips
<test the link, arrive 10 min early, dress code if known, salary: "leave it to me">

Questions before the day? Call me: <recruiter phone>
```

**Rules:**
- Pointers refer to the candidate's real experience. Never coach anyone to invent or exaggerate.
- Never coach answers to illegal questions. Add one line: "If you're asked anything personal (age, family plans, health, religion), you don't have to answer. Tell me afterwards."
- Gap questions: help the candidate be honest and show how they'd close the gap.

### 3. Interviewer brief (for the client)

Keep it short. A hiring manager reads it in 2 minutes. Save to `interviews/<name>-interviewer-brief-round<n>.md`.

```
Subject: Quick brief: <Candidate>, <date time>
• Why we put <first name> forward: <2 strongest evidence points>
• Worth probing: <1–3 areas from the scorecard gaps / round 1 feedback, framed as questions to ask>
• What <first name> wants: <motivation, notice, salary in range (only if consent to share)>
• Logistics: <time, link, length>
```

Only include job-related probing points. Never suggest questions about protected characteristics.

### 4. Approval and sending (checkpoint)

Show both documents, then ask: "Send the prep pack to Priya and the brief to Dana? (send both / edit / candidate only)"
- **Gmail:** send directly, with attachments supported. Claude may ask per send.
- **Outlook:** Microsoft 365 is read-only unless an admin enabled writes, and write actions don't support attachments. Paste the pack into the email body or share a OneDrive link, otherwise create drafts or `outbox/` messages, and say so once.
- Under `exceptions_only`, the candidate prep pack can go automatically, since it's a routine message to a candidate in active process. The interviewer brief is a client message and always needs approval unless a client lesson says otherwise.
- Best timing: send the prep pack 1–2 days before the interview. If the interview is more than 3 days away, schedule it or add it to `next_action`.

## Save

- Follow `_system/operating-rules.md` §5 for `crm_mode`.
- Candidate file History: "Prep pack sent for Round 2" and "Interviewer brief sent to Dana".
- Add a line to `activity-log.csv` for each document sent.
- Pipeline `next_action`: "Prep call with Priya (optional)" or "Collect feedback after <date>", with the due date set to the interview date.

## Human checkpoint

The interviewer brief needs the recruiter's approval, as does any research that uses paid credits. Prep calls are the recruiter's choice. Offer a 10-minute call outline if they want to do one. The send question in step 4 is the one ask. Add the next step to it only briefly: "…and I'll collect feedback from both straight after the interview on Wednesday" (`interview-feedback`).

Learn what this client actually asks about ("Acme always does a system-design whiteboard in round 2") from the interview feedback, and save it as a `client:<slug>` lesson per `_system/learning-loop.md`. Future prep packs for that client get sharper every time.
