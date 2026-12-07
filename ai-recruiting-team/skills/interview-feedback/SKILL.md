---
name: interview-feedback
description: >
  Collects and chases feedback after submissions and interviews, from the client and from the
  candidate, records it, and turns it into the next move: book the next round, prepare the offer,
  or close kindly. Use it whenever the user says "chase Dana for feedback", "any feedback on Priya",
  "how did the interview go", "debrief Priya", "the client hasn't replied", "get feedback on the
  shortlist", "Dana said no", pastes client feedback, or a submission or interview has had no
  response for 2 working days.
metadata:
  version: "1.0.0"
  department: interviews
---

# Interview Feedback

Silence after a submission or an interview is where good candidates get lost. They take other offers while the client "thinks about it". Get feedback fast from both sides, write it down accurately, and turn it into a clear next step the same day.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. Read `agency-profile.md`, `connections.md`, `playbook/lessons/interview-feedback.md` and `playbook/lessons/client-<slug>.md` (some clients have known habits: "Dana replies on Fridays", "always call, never email").
2. **Who's waiting?** If the user named someone, use them. Otherwise list the pipeline rows at `Submitted` or `Client Interview` where the last interview or submission was 2+ working days ago with no feedback logged.

## 1. Collect from the candidate (right after an interview)

The candidate debrief comes first. It's quicker to get, and it arms the recruiter before the client calls.
- Send (or prepare for a call) 4 short questions: how did it go, what did they ask, how do you feel about the role and the team now, anything that worries you? Plus: are other processes moving?
- Record the answers in the candidate file. Watch for cooling ("not sure about the commute after all") and new competing offers. Pass them to `offer-and-close`'s risk check.

## 2. Chase the client

- **Submitted with no response:** after 2 working days, a short, useful nudge: one line on why this person fits, plus a soft deadline when there's real urgency ("Nina is in final round elsewhere next week").
- **After an interview:** ask the same day or the next morning for a quick yes, no or maybe, then details. Offer a 5-minute call: hiring managers often give feedback faster by phone. Prepare 3 questions for that call: would you like to see them again? What stood out? Any concerns we should test or answer?
- **Escalate gently:** a second nudge after 2 more working days. After that, flag it to the recruiter with a suggestion ("call Dana; 3 candidates waiting 9 days"). Never chase the same person more than twice a week.
- Use only real urgency. Never invent a competing offer.

Client messages need the recruiter's approval unless the client lessons say chasers are routine.

## 3. Record what was said

When feedback arrives (email reply, or notes pasted from a call):
- Write it in the candidate file under the job, dated and attributed ("Dana, by phone"). Keep it accurate. Use quotes for anything that matters.
- Keep anything that touches protected characteristics or personal life out of the files ("seemed a bit old for the team", "she has young kids"). Tell the recruiter in one line, because a client saying this is a legal risk for the agency too (`_system/guardrails.md`).
- Update the pipeline: the stage, `next_action`, `next_action_due`, `last_contact`.

## 4. Turn it into the next step

| Feedback | Next step |
|---|---|
| Yes, next round | `schedule-interviews` for round n+1 and `interview-prep` built on this feedback |
| Yes, offer coming | `offer-and-close` (readiness card and offer brief) |
| Maybe, or "we want to see more people first" | Ask what would turn it into a yes. Ask when they'll decide. Offer to recalibrate the search (`add-a-job` update) |
| No | Record the reason (`Rejected`, `by client: <reason>`). Draft a kind, honest update to the candidate with the useful, job-related part of the feedback (`candidate-updates`) |
| Repeated no's for the same reason | Point out the pattern ("3 rejected for lack of healthcare data experience: should that be a must-have?") and offer to update the brief |

## Save

- Candidate file: feedback from both sides, dated.
- Pipeline row: stage, next action and due date.
- `activity-log.csv`: one line per chase, feedback received and decision.
- When a client's feedback shows a lasting preference ("Dana always wants a take-home"), offer to save it as a client lesson.

## The one ask

End with a single ask covering the drafts and the next step, for example: "Dana said yes to round 2 for Nina and no to Omar (wants more Databricks). The round-2 request to Nina and a kind update to Omar are ready. Send both, and book round 2?"

## Big batches

For a sweep across many candidates waiting on feedback, hand it to the **interview-coordinator**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
