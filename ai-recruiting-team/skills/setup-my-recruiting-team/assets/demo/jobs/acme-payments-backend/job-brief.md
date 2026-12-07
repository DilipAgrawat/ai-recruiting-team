# Senior Backend Engineer — Acme Payments
J-0004 · Status: open · Opened 2026-11-23 · Fee: 20% of first-year base ($34,000–38,000) · Exclusivity: exclusive until 2027-01-08 · Priority: high
Items marked (suggested) are our read, not the client's words.

## The role in one paragraph
Acme Payments is an Austin fintech (about 300 people) that processes card and ACH payments for mid-market merchants and pays them out. Rachel Okafor, Director of Engineering for the Payments Platform, needs a Senior Backend Engineer to join the 7-person team that owns payment intents, refunds and the merchant ledger. The work is moving the refund and payout flows from a Java monolith to event-driven services in Go and Java, keeping every money movement idempotent and reconcilable. The person will own services in production, join the on-call rotation (one week in six) and mentor two mid-level engineers. This is the team Kai Nakamura joined as Platform Engineer in November.

From the job ad (useful for spotting copied wording): *"You'll design idempotent, highly available payment APIs that move money safely at scale."*

## Must-haves (3–5)
1. **5+ years building production backend services in Go or Java.** Deep in one of them; Rachel doesn't need both.
2. **Payments, fintech or money-movement systems.** Has built (not only integrated with) something like card processing, payouts, ACH, a ledger or reconciliation. Lending, banking or billing cores count (suggested).
3. **Event-driven distributed systems.** Kafka or a similar log/queue, with idempotency, retries and exactly-once-style thinking. Another broker (RabbitMQ, IBM MQ, NATS) is acceptable if the patterns are there (suggested).
4. **Relational data for transactional systems.** PostgreSQL or MySQL at real volume: schema design, migrations, consistency.
5. **Owns services in production.** On-call, observability, incident response and postmortems.

## Strong pluses
- PCI DSS scope work (tokenization, scope reduction)
- Card network or rail knowledge: ISO 8583, NACHA/ACH files, RTP
- Double-entry ledger design
- AWS, Kubernetes, gRPC
- Mentoring mid-level engineers
- Both Go and Java (nice, not needed)
- Not screened on: degree, "passion for fintech", years beyond 5.

## Deal-breakers
- **Hybrid in Austin, 3 days a week (Tue–Thu)** at Acme's office near the Domain. Must live in the Austin area or move before the start date. Relocation help: up to $5,000 (Rachel).
- **No visa sponsorship, now or in the future.** Must be authorized to work in the US without sponsorship (Acme's policy for this team, per Tom Brennan). Ask candidates; never guess.
- **Pay ceiling: $190,000 base, hard.** Rachel said no exceptions on this req; a staff-level budget would need a different role.
- **Notice:** none set; Rachel wants a start by late January 2027.

## Pay & package
- Base **$170,000–190,000**.
- Bonus: 10% target, paid annually.
- Equity: RSUs, about $40k over 4 years (Rachel; exact grant set at offer).
- Benefits: medical/dental/vision, 401(k) with 4% match, 20 days PTO.
- Relocation: up to $5,000.
- Salary check against live job ads: not run (no job-data source connected in the demo). Our read: the range is fair for senior backend in Austin fintech, a little under what big-tech Austin offices pay (suggested).

## Location & work mode
Austin, Texas, United States. Hybrid, Tue–Thu in the office near the Domain (North Austin). Perm, full time.

## Interview process
1. Tech screen, 60 min, with a senior engineer (coding in Go or Java, candidate's choice).
2. System design, 75 min: "design a refund service that never double-refunds".
3. Final onsite, half a day: pairing session, team lunch, 45 min with Rachel.
Tom Brennan schedules. Rachel promises feedback within 2 working days of each stage. Whole process about 2–3 weeks.

## Selling points
- **Real ownership of money movement**: refunds and payouts are being rebuilt now, so this person shapes them.
- **Modern stack, sensible pace**: Go and Java services on AWS/Kubernetes, Kafka; on-call is one week in six with a follow-the-sun handoff after 19:00.
- **Rachel as a manager**: ex-payments-processor engineer, runs blameless postmortems, promoted two engineers to senior this year (Rachel).
- **Kai Nakamura (our placement) says the team is "the calmest on-call I've done"** (week-1 check-in).
- Only 3 office days, and the office is on the Red Line (suggested).

## Fillability
**Medium.** Factors: the payments must-have narrows the Austin pool; the $190k ceiling is fair but firm; no sponsorship rules out part of the pool. Levers: 1) accept adjacent money-movement experience (lending, banking cores, billing) as payments; 2) lead with on-call quality and ownership, which matter to seniors more than another $10k.

## Questions for the client
- Would Rachel see someone strong in Java but with only integrator-side payments (checkout, PSP integrations)?
- Is RabbitMQ / IBM MQ experience fine in place of Kafka if the patterns are there?
- Any flex on the ceiling at all, for example a sign-on bonus instead of base?
- Who else is on the interview panel for the final?

## Sector specifics
Payments company: post-offer background check (standard, through Acme's provider). Candidates touching card data complete PCI DSS awareness training in week 1. No licence or registration needed.

## Target companies / titles
**Titles:** Senior Backend Engineer · Senior Software Engineer (Payments) · Staff Engineer (only if happy within the range) · Senior Java Developer · Senior Go Engineer · Payments Engineer
**Companies (suggested):** Austin fintech and payments teams, card processors and issuers, banks' digital teams, payroll and payouts companies, e-commerce checkout teams (as the adjacent pool). Exclude: Acme Payments (the client).

## Search plan
**Sources, in order:**
1. Northwind's own database and `imports/` (free).
2. Inbound applicants from the job ad (LinkedIn Jobs, Indeed) and referrals.
3. LinkedIn public profiles via Apify (not connected in the demo).
4. GitHub for Go contributors in Austin (not connected in the demo).
**Inputs:** titles above; skills Go, Java, Kafka, PostgreSQL, payments, ledger, ACH, ISO 8583; location Austin + 50 miles; exclude Acme Payments.
**Volume:** 40–60 profiles for a first pass.
**Last run:** no outside sourcing yet. **8 CVs received 2026-11-30 to 2026-12-05 and waiting to be screened in `imports/acme-cvs/`** (6 ad applicants, 1 referral from Kai Nakamura, 1 reply to Dana's LinkedIn message). They're logged in the CRM at stage Interested, unscored.

## Notes from the hiring manager
- Intake call with Rachel, 2026-11-23: "I'd rather see three people who've actually moved money than ten who've read about it."
- "Go or Java, I don't care which. I care that they've been paged at 2am for a payments incident and know what they changed afterwards."
- Rachel wants a 3-line summary at the top of every submission (also saved as a client note).

## Changes
- 2026-11-23: Brief created from Rachel's JD and intake call.
- 2026-11-24: Job ad posted on LinkedIn Jobs and Indeed. Exclusive until 2027-01-08 confirmed by Tom Brennan.
- 2026-12-05: 8 CVs saved to `imports/acme-cvs/` for screening.
