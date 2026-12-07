# Data Engineer — Brightline Health
J-0003 · Status: open · Opened 2026-11-02 · Fee: 20% of first-year base ($30,000–34,000) · Exclusivity: no (one other agency on it, per Alisha Grant) · Priority: high
Items marked (suggested) are our read, not the client's words.

## The role in one paragraph
Brightline Health is an Austin health-tech company (about 180 people) whose app helps patients find and book care. Kevin Duarte, Head of Data Platform, is hiring a Data Engineer to build and run the pipelines behind care-navigation analytics and the ML team's features: ingesting claims and appointment data, modelling it in Snowflake, and keeping it HIPAA-compliant. Team of 5 (3 data engineers, 2 analytics engineers). Owned by Sam.

## Must-haves (3–5)
1. **Python and SQL in production pipelines**, used daily.
2. **Orchestration and transformation**: Airflow (or Dagster/Prefect) and dbt, built and maintained.
3. **A cloud data warehouse**: Snowflake ideal; BigQuery or Redshift fine (Kevin).
4. **AWS data services**: S3 plus some of Glue, Lambda, Kinesis.
5. **Data modelling**: has designed warehouse models, not only moved data.

## Strong pluses
- Healthcare data: HL7, FHIR, claims (837/835), HIPAA. Nice, **not needed** (Kevin).
- Spark for the bigger claims backfills
- Kafka or Kinesis streaming
- Terraform
- Mentoring analytics engineers (suggested)

## Deal-breakers
- **Hybrid in Austin, 2 days a week** (Tue + Thu). Must live in the Austin area.
- **Sponsorship:** Brightline supports **H-1B transfers** but not new petitions (Alisha Grant). Candidates who need a brand-new petition: not this role.
- **Pay ceiling:** $170,000 base.
- **Start:** by mid-January 2027 (target 2027-01-11).

## Pay & package
- Base **$150,000–170,000**. No bonus. Equity: options, amount set at offer.
- Benefits: medical/dental/vision, 401(k) 3% match, unlimited PTO (in practice ~20 days, per Kevin).
- Salary check: not run (no job-data source connected in the demo).

## Location & work mode
Austin, Texas, United States (East Austin office). Hybrid, Tue + Thu. Perm, full time.

## Interview process
1. Round 1: technical with Kevin, 60 min video (SQL + pipeline design).
2. Final: onsite, 3 hours: Kevin + 2 data engineers (modelling exercise, Airflow debugging, culture).
Alisha Grant schedules. Kevin says feedback within 2 days; in practice it has been slower.

## Selling points
- **Patient-facing impact**: the pipelines decide how fast people get booked into care.
- **Small team, real ownership**: 3 data engineers own the whole platform.
- **Modern stack**: Airflow, dbt, Snowflake on AWS; no legacy Hadoop.
- Only 2 office days (suggested as a pitch for Austin locals).

## Fillability
**Medium–High.** The stack is common in Austin and the range is fair. Risks: Kevin's slow feedback (we have already lost time on Devon) and a second agency on the role. Levers: 1) agree a 48-hour feedback promise with Kevin by phone; 2) keep the shortlist tight (3–4 people) so he reviews it.

## Questions for the client
- Can Kevin commit to feedback within 48 hours, given candidates have other offers?
- Who's the other agency, and have they sent anyone we're about to send?
- How heavy is on-call for data (the JD doesn't say)?

## Sector specifics
HIPAA: new hires complete HIPAA training in week 1 and sign a confidentiality agreement. Post-offer background check. No licence needed.

## Target companies / titles
**Titles:** Data Engineer · Senior Data Engineer (if within range) · Analytics Engineer (strong dbt + Python) · Data Platform Engineer
**Companies (suggested):** Austin health tech and insurance data teams, Austin SaaS analytics teams, consultancies with healthcare practices. Exclude: Brightline Health.

## Search plan
**Sources, in order:** Northwind database (free) → ad applicants → LinkedIn via Apify (not connected in the demo).
**Inputs:** Python, SQL, Airflow, dbt, Snowflake, AWS; Austin + 30 miles; exclude Brightline.
**Last run:** 2026-11-12 (Sam, LinkedIn by hand + database). Shortlist so far: Leah Morgan (final round 2026-12-07), Devon Clarke (round 1 done 2026-11-30, feedback overdue), Sofia Marchetti (CV with Kevin since 2026-11-24), Ben Adeyemi (screened, held).

## Notes from the hiring manager
- Intake 2026-11-02: "dbt and Airflow are the day job. Healthcare data is a bonus, I can teach FHIR."
- After Leah's round 1 (2026-11-24): "Strong modelling, best SQL I've seen this year. Bring her in."

## Changes
- 2026-11-02: Brief created from Kevin's intake call.
- 2026-11-24: Leah Morgan through to the final round.
- 2026-12-02: Leah's final round booked for Mon 2026-12-07 10:00.
