---
name: add-a-job
description: >
  Turns whatever a recruiter has about a role (a bloated client job description, rough intake
  call notes, a call transcript, a hiring manager's email, a job-ad link, or a draft saved during
  setup) into a sharp job brief that sourcing and screening work from. It covers real must-haves,
  deal-breakers, selling points, a fillability check, questions still to ask the client, and a search plan,
  and saves the job to the CRM. Use it whenever the user says "add a job", "new role", "new search",
  "set this up", "here's the JD", "here are my call notes", "finish the job", "the client changed
  the requirements", or pastes or uploads anything describing a role they need to fill, even if
  they jump straight to "find me candidates for this".
metadata:
  version: "2.0.0"
  department: front-desk
---

# Add a Job

A good brief is the difference between a search that fills and one that burns a week. Client job descriptions are usually wish lists. The recruiter's job, and yours, is to find out what the hiring manager will actually hire, what would make a happy person move, and whether the job is worth working at all. Do it fast. It should cost the recruiter about two minutes.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. Read `agency-profile.md`, `connections.md`, `playbook/lessons/add-a-job.md` and, if the client is known, `playbook/lessons/client-<slug>.md`. Missing lesson files just mean nothing has been learned yet.
2. Work out which situation this is:
   - **New job:** something pasted, uploaded or linked. Read links with web tools when available, and read "it's in the ATS" from the CRM.
   - **Finishing a draft:** `jobs/<slug>/job-brief.md` exists as a raw draft. Setup saves pasted jobs this way. Build on it; don't start over.
   - **Update:** "the client changed…". Go to *Updating a job*.
3. **How many questions:** up to 3 normally; none if the input already answers everything the recruiter could know (gaps only the client can fill go on the client list). If the user is in a hurry (the setup hand-off for the job saved during setup, or "just do it" now), ask one: the single answer that most improves the brief, usually the selling points or a missing pay figure. A profile note that the user is busy means keep questions few and useful, not none.

`references/brief-guide.md` has the detail behind every step below: intake priorities, the fillability scorecard, sector add-ons, funnel maths and an example brief. Read it the first time you use this skill in a session.

## 1. Draft the brief

Fill the `job-brief.md` template in `_system/data-model.md`. Keep two things visibly apart:
- **What the client or recruiter said:** facts, quoted or closely paraphrased.
- **Your read:** inferences such as title variations, adjacent skills, likely target companies and a proposed priority, each marked `(suggested)`.

**Must-haves: 3–5, chosen with care.** Long lists kill searches. No real hire has ever met every line of a wish-list JD. If the input lists 15, propose the 3–5 that matter most and move the rest to *Strong pluses*. Never silently drop or soften something the client stated. A trimmed item moves to pluses marked "client listed this; suggest treating it as flexible", and it goes on the questions for the client. Two kinds are worth flagging gently, because they often shrink the pool without predicting performance:
- **Years of experience:** "8+ years" predicts little.
- **Degree requirements:** often there by habit.

Flag these rather than deciding for the client. Move them to pluses when the JD is clearly a wish list or the recruiter agrees. When a client states a short, firm list (common for contract roles, where vendor rules may enforce a years minimum), keep the number and add "worth asking if this is firm".

Where you can, state a must-have as what the person will do ("has built and run Spark pipelines in production") rather than a credential.

**Deal-breakers:** location and work mode, salary or rate ceiling, right to work or sponsorship, notice period, shifts, travel, required registrations or licences.

**Selling points:** what makes this better than a good job they already have, in the specifics the client or recruiter gave: the manager, the stage, the product, the money, flexibility, growth. Recruiters usually know these from the call, so if the input has none, they're worth one of your questions. If they still aren't known, leave the section empty with a note. Don't fill it with "great culture". Missing selling points hold up outreach, not sourcing.

**Client preferences that could be unfair:** record them, but turn them into something fair. Some sound reasonable but can disadvantage people for protected reasons:
- "No unexplained CV gaps" becomes "ask about gaps on the screening call; a gap is never a reason to reject".
- "Young and energetic" gets declined, per `_system/guardrails.md`. Offer the job-related version instead.

## 2. Ask the recruiter only what they know, and gather the rest for the client

Recruiters often can't answer questions only the hiring manager knows. Asking them anyway wastes a turn. So split the gaps:
- **Ask the recruiter** (within the question budget above, with options, only where the answer changes the brief or the search now). Typical questions: salary or rate if it's missing, the real must-haves if the JD is a wish list, the selling points, exclusivity, and a deal-breaker you can't infer. Skip anything the input already answers. Exclusivity fits as a quick add-on to another question ("just you, or other agencies too?"): only the recruiter knows it, and it changes the fillability read.
- **Questions for the client** go into the brief: a short list (3–6) the recruiter can raise with the hiring manager. Choose from the intake priorities in the reference: how long it's been open and what's been tried, why the last person left, the interview steps and how fast they can move, exclusivity, flexibility on the items you trimmed, and "why do people choose you over [competitor]?". Offer to turn the list into a short email to the hiring manager, drafted for approval and never sent without it. Keep the email to questions. Don't commit the agency to anything in it (a shortlist deadline in exchange for exclusivity, say). Suggest that kind of offer to the recruiter instead.

## 3. Fillability check

Give the job a quick, honest read on whether it will fill. This helps the recruiter prioritise their desk and see what to fix with the client. Use the scorecard in the reference:
- **Rating:** High, Medium or Low.
- **The 2–3 factors behind it**, for example: contingent with 2 other agencies; salary below market; fast two-stage process; greenfield role that's easy to sell.
- **One or two levers**, for example: ask for two weeks' exclusivity; check the salary; get interview slots booked in advance.

Keep it advisory and short. It's a judgment, not a verdict. Unknown factors count as unknown, not as bad.

## 4. Salary reality check (when it helps)

Do this when the salary is missing, looks off, or the user asks. Pick the cheapest source that works:
1. **The agency's own data:** recent placements and jobs with similar titles. Free.
2. **Web search**, if available. Free: a quick look at posted ranges for the title and location.
3. **Apify job data**, if connected and the job-data sources allow it: Glassdoor/LinkedIn Jobs/Indeed actors from `_system/apify-actors.md`, after `_system/credit-guard.md` (estimate, ask, cap, log).

Report a range, the number of postings it's based on, and where the client's number sits. Be honest about precision: posted ranges match actual pay only about two-thirds of the time. If the number is low, give the recruiter one line they can use with the client, backed by the data.

If no source is available, say so in one line and note it in the brief ("salary not yet checked"). A general-knowledge read ("looks in line with NHS Band 6") is fine if it's labelled as rough and unverified. Then mention how to get a real check (web search, or Apify once connected).

## 5. Search plan

Write the *Search plan* section for the sourcing team (`rediscover-candidates`, `source-candidates`), which runs it. The user never has to type a search.
- **Sources, in order:** the agency's own database and the `imports/` exports first (free), then the profile's `candidate_sources` that suit this role: LinkedIn/GitHub via Apify for professional roles; the agency's own job ads, the database and job-board exports for nursing, care, trades and warehouse. Then contact data (Apollo/Clay) only for the people worth contacting.
- **Inputs:**
  - 4–8 title variations
  - core skills and their synonyms
  - locations in full, including nearby towns and both spellings where relevant ("Bengaluru"/"Bangalore")
  - 10–20 target companies (suggested; verified on the first search)
  - exclusions: the client itself, the agency's other clients (off-limits), and anyone the user names. If the client is confidential, note "exclude the client once named" and ask for the name privately when convenient, since the client could be on the target list.
- **Volume:** how many profiles to source, with the reason. Use the funnel maths in the reference. Most perm roles need 60–100 sourced profiles for one hire. Go higher when a hard filter, such as a short notice period or a niche licence, removes many people.

Add any **sector add-ons** from the reference that apply: healthcare registrations and checks, contract rate type and engagement model, India notice periods and buyouts, and so on.

## 6. Save, then show

Save first, so nothing is lost if the session ends:
- `jobs/<client-slug>-<role-slug>/job-brief.md`, following the naming in the data model. An unnamed client gets a short description in the slug.
- A jobs table row: the next ID, or the existing row when finishing a draft. `status: open`.
- A clients table row with the hiring manager, if the client is new and named. Fill fee and terms from the agency profile, noting "agency defaults, not yet agreed with client". If the client is confidential, don't add a placeholder; note it in the brief.
- A line in `activity-log.csv`.

Then show a compact version: role, must-haves, deal-breakers, pay, selling points, fillability with its levers, questions for the client (with the email offer as one line there, such as "Say 'email Gemma' and I'll draft these for you to approve"), and the search plan in one line. The compact brief can run longer than a usual report. End with one ask that covers both approval and the next step (section 7), for example:
> Does this match what the client really wants? Tell me anything to change. Otherwise I'll search your own candidates first.

If there's nothing to search yet, say what's needed in the same ask ("…Otherwise, drop in your Naukri export and I'll start there").

Corrections update the saved brief. If a correction is something this client always wants, offer to save it as a client lesson (`_system/learning-loop.md`). Replies like "go", "good enough" and "looks fine" mean the brief is approved *and* the search can start. Don't ask a second time.

## 7. Next step, honestly

Offer what can actually happen with this office today:
- **Data in the database or `imports/`:** "Want me to search your own candidates first? It's free."
- **Apify connected:** add "then look outside. I'll show you the cost first."
- **Nothing to search yet:** offer the quickest route: drop in an export or CVs (a Bullhorn export, Naukri results, Indeed CV downloads). Suggest connecting Apify (about 3 minutes, step by step) only where outside search suits the niche. For nursing and care, offer a job ad draft instead.

On a yes, or if the user already said "go", hand over to `rediscover-candidates`, then `source-candidates`.

## Updating a job

1. **Compare each change with what the brief says now.** Users describe changes loosely: "budget goes up to $180k" is a cut if the brief already says $185k. If a change might mean the opposite of how it's worded, use your question on it.
2. Edit the same brief in place and add a dated line to its *Changes* log, such as "2027-01-08: now remote (US); salary ceiling $185k → $180k, no stretch; Kafka dropped". Update the job's row in the jobs table and add a line to `activity-log.csv`.
3. Re-check what the change affects: the must-haves, the search plan, the salary position and the fillability rating. If the brief is from an older version and has no fillability or client-questions section, add them now.
4. End with one next step. If candidates are already in the pipeline, lead with the re-score and fold in a widened search when there is one: "Want me to re-score the 6 people in this pipeline against the new brief? Going remote opens this up a lot, so a fresh search is worth it after." Hand over to `screen-resumes` on yes. Point out anyone the change newly affects, for example people now in range on location or possibly over the new pay cap.

## Feedback

After the brief is approved, a single 👍/👎 is enough. On a 👎, follow `_system/learning-loop.md`. Briefs that missed the mark usually point to something this client cares about, so save it as a client lesson.
