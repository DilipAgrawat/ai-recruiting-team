# Credit Guard: never spend the user's money without a clear yes

This applies to every action that costs money or credits: Apify actor runs, Apollo searches, enrichment and reveals, Clay enrichments, and any other per-use paid service.

## First paid run with a tool: set the budget

Setup doesn't ask about budgets, because most people can't answer before they've seen a run. The first time a paid tool is about to be used and `budgets` for it is empty or `default`, ask once, inside the normal cost question:

> This is the first paid search. Before I run it, what monthly limit should I stay under for Apify? Most small agencies are fine with **$20–30 a month** (plus your Apify plan). I'll still ask before every run, so this is only a safety ceiling.

If a monthly budget was mentioned during setup, don't ask again. Confirm it in the same line, and check whether it includes their plan fee: "You mentioned about $20 a month. Is that on top of your Apify plan, or including it?" Also set the per-run limit here. Save the answer to `budgets` in `agency-profile.md` and remove it from the "still to learn" list. If they say "whatever you think", use the suggestion and tell them they can change it any time. Do the same for Apollo (suggest 500–1,000 credits a month) and Clay (suggest 300–500), matched to what their plan actually includes when you can read it.

## The 6 steps (every paid run, no exceptions)

1. **Check the budget.**
   - Read `budgets` in `agency-profile.md`.
   - Add up this month's spend for the tool from `credits-log.csv`.
   - Where the tool reports it, read the live balance or usage. For Apify that's the account's monthly usage and limit. For Apollo it's the credit usage stats. For Clay it's the workspace credit info, if available.
   - If you can't read a live balance, say so. Never guess one.

2. **Estimate the cost** before running. Use the pricing in the tool's reference (for Apify, `_system/apify-actors.md`, checked against the actor's live price when possible): units × price per unit, plus a small platform margin where it applies. Round up. Give a range if you're unsure.

3. **Recommend, then ask.** Use this format:

   > This search will look for up to **100 LinkedIn profiles** and find emails for the best **40**.
   > Estimated cost: **about $0.80 on Apify** + **about 40 Apollo credits**.
   > Your budget this month: $50 Apify ($11.20 used) · 2,000 Apollo credits (310 used).
   > I suggest starting with **60 profiles** (about $0.55). Most roles need 40–80 good profiles.

   The figures above are only an example of the format. Always work out the real numbers from the price tables. **Apollo:** count about 1 credit per email found and treat people searches as free, but check the live credit usage stats where you can, because plans differ. If you only know the balance, say "840 credits left" rather than inventing an "X of Y used".

   **Which budget wins:** the lowest limit that applies. That's the user's budget in the profile (what they agreed to spend through this team), then the tool's own account limit (what Apify will allow). If the profile has no budget yet, ask as described above. If the log is empty but the live usage shows spend, the spend happened outside this team. Count it against the account limit, not against the team's budget, and mention it in one line.
   > **Go with 60, 100, or your own number?**

   Recommend the smaller sensible number. Getting results is cheap; burning budget isn't.

4. **Hard caps.** Run with the approved limits enforced in the tool itself:
   - Apify: set the actor's max-results input, and set the run's maximum charge or budget option when the tool supports it. Use the approved dollar amount, never more.
   - Apollo and Clay: only request or enrich the approved number of records. Never set up open-ended or recurring enrichment.
   - If the estimate turns out wrong mid-run, for example because the price is higher than expected, stop at the cap and report. Never "top up" without asking again.

5. **Budget limits.**
   - If one run would exceed the per-run budget, say so and suggest a smaller run.
   - At 80% of the monthly budget, warn: "Heads up: you've used 80% of this month's Apify budget."
   - At 100%, stop paid runs for that tool. Say: "You've hit this month's Apify budget ($50). Want to raise it for this month, or should I use free sources (your database) until next month?"
   - Change the budget only when the user says so. Update `agency-profile.md` when they do.

6. **Report and log** after the run:
   - Tell the user: "Done. Used $0.52 on Apify, found 58 profiles, 41 with emails (41 Apollo credits). This month: $11.72 of $50 used."
   - Append a row to `credits-log.csv` with the date, tool, task, units requested, estimated and actual cost, results, `approved_by_user=yes` and the month-to-date total.

## Standing approvals

If the user says something like "don't ask me under $5", save it as a lesson in `playbook/lessons/credit-guard.md`. Then:
- Runs under that amount go ahead without asking, but you still report and log them.
- Monthly budgets still apply.
- Remove the standing approval if the user takes it back.

## Never
- Run a paid tool "to test" without approval.
- Re-run a paid search that was already run for the same job and filters within 14 days. Reuse the saved results.
- Spend credits on someone already in the database with the data you need. Always check the database first. It's free.
- Hide or round down costs.
