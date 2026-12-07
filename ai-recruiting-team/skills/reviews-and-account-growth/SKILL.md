---
name: reviews-and-account-growth
description: >
  Turns successful placements into reviews, referrals and repeat business: asks for testimonials and
  reviews at the right moment, asks happy candidates and clients for referrals, checks with existing
  hiring managers about other roles, and tags placed candidates who may become clients. Existing
  relationships only, no cold business development. Use it whenever the user says "ask happy clients
  for reviews", "get a testimonial from Acme", "ask Priya for a Google review", "does Acme have any
  other roles", "grow our accounts", "who should I ask for a review", or a placement passes its guarantee.
metadata:
  version: "2.0.0"
  department: placement-care
---

# Reviews and Account Growth

Every successful placement is a chance for three things: a review, a referral, and the next role from the same client. Ask at the right moment, keep it short, and never pester.

## Before you start

1. Follow `AI Recruiting Team/_system/operating-rules.md`. If there's no office folder, offer setup or quick start first.
2. Read:
   - `agency-profile.md` (tone, sign-off; look for a review link such as Google Business Profile or Trustpilot in the notes, and ask once if none is recorded)
   - `connections.md`
   - `playbook/lessons/reviews-and-account-growth.md`
   - `playbook/lessons/client-<slug>.md` for each client in scope
   - the placements and clients tables
3. **Who's in scope?**
   - Ask-ready placements: `placement_status` of `guarantee_complete`, or `started` and past day 30, with no review or referral ask already logged in `activity-log.csv`.
   - Clients with at least one successful placement.
   - Everyone already asked within the last 90 days is excluded. Never ask the same person twice for the same thing within 90 days. That includes referral asks sent by `referrals-and-talent-pool`, so check `activity-log.csv` for both skills.

## Steps

### 1. Pick the right moments
Rank the opportunities by sentiment and timing, and use recorded signals only: positive check-in notes, a thank-you email, fast invoice payment, a promotion.

| Moment | Ask |
|---|---|
| Positive day-30 or day-60 check-in from the candidate | Review of their candidate experience + referral ask |
| Guarantee complete and client happy | Client testimonial + "any other roles coming up?" |
| Client praises the hire in a check-in | Testimonial, quoting their words back for approval |
| Placed candidate promoted or becomes a manager | Congratulations + "if you're ever hiring, we'd love to help" |
| Hiring manager moves to a new company | Congratulations + an offer to help them build their new team. This is an existing relationship, so it's in scope. |

Each message carries **one** ask. Where the table pairs two, send the first now and save the second for the next touch, at least a few weeks later.

**Fill the gaps first:** a guarantee is complete only when `placement-aftercare` has marked it so. If there's no review link, ask once and skip review asks until there is. If there's no client contact, ask who to write to. For an old placement with no recent news, send a friendly check-in first, never an ask out of the blue.

**Never ask** when the latest check-in shows risk or a problem, when an invoice is disputed or overdue, or when the person has `do_not_contact=yes`.

### 2. Draft the asks
All drafts follow `_system/writing-style.md`: 40–80 words, personal, with one clear ask.
- **Testimonial (client):** thank them, remind them of the result (for example, "Priya's now leading your payments migration"), and ask for 2–3 sentences. Offer to draft it for them from what they've already said, sent for their approval before use.
- **Review (candidate or client):** a direct link to the agency's review page, with one line on why it helps.
- **Referral (candidate):** "Who's the best [role type] you've worked with? I'd love to help them the way I helped you." Make it easy to reply with just a name.
- **Account growth (hiring manager):** short and helpful. For example: "Glad Priya's working out. Anything else coming up on your team this quarter? Happy to get ahead of it." Personalize with recorded signals, such as a growing team or a past mention of future hiring.
- **Future client note (placed candidate):** if a placed candidate now manages people, tag them `future-client` in their record and remind the recruiter at a sensible time (around 6 months in). There's no cold selling.

Under every `approval_style`, these are first-of-their-kind asks, so batch them for approval.

### 3. Handle replies
- **A testimonial arrives:**
  - Save the exact words in `playbook/templates/testimonials.md` with name, title, company, date and the permission status.
  - Ask permission to publish with their name if it wasn't explicit.
  - Never edit what they said beyond a typo fix, and only with their OK.
- **A referral arrives:**
  - Create the candidate (check for duplicates first), with `source: referral` and `source_detail: <referrer>`.
  - Draft a warm intro message using the referrer's name, but only if the referrer agreed to be named.
  - Thank the referrer.
  - If the agency has a referral bonus recorded in the profile, mention it accurately. Never invent one.
- **The client mentions a new role:**
  - Log it.
  - Offer: "Want me to set up the new role now?", which hands over to `add-a-job`.
  - Tell the recruiter it's a hot lead.

## Save

- CRM per `crm_mode`:
  - notes on the client and candidate records
  - new referral candidates
  - the `future-client` tag
  - next actions for follow-ups (one gentle nudge after 7 days, then stop)
- `playbook/templates/testimonials.md`: approved testimonials.
- `activity-log.csv`: one line per ask, reply and outcome. This is how the 90-day no-repeat rule is enforced.

## Human checkpoint

- Every ask is approved in a batch before sending. They carry the agency's reputation.
- Publishing a testimonial needs the giver's explicit permission, recorded.
- Never offer incentives for reviews where the review platform's rules forbid it.

End with one ask: the batch approval, plus the hottest lead if there is one. For example: "3 asks are ready below. Send all? Also, Acme mentioned they're growing the data team. Want me to set that up as a new job?"

Save corrections per `_system/learning-loop.md`: "never ask Acme for reviews, they have a no-endorsement policy" (client scope), or "only ask for Google reviews, not Trustpilot" (skill scope).

## Big batches

With many placements to look through, hand the search for good review or referral moments to the **placement-care-agent**. It returns results only. Merge them here; approvals, sending and saving stay in this skill.
