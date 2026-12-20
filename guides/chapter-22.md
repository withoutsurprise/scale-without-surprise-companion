# Chapter 22 · Run a capacity review that can still change a decision

Start with decisions due before the next meeting. Look out as far as the longest supply lead time you depend on. Circulate a common report to everyone at the same time, a few working days ahead. Fix errors, keep unresolved disagreements visible and invite the people who can act on the items you need to settle.[^ch22_preread]

## Keep the forecast the decision used

In the constructed launch, a 10,000 requests/s baseline and a 12,000 staged estimate miss the 12,800 peak by 2,800 and 800, respectively. In the delayed scenario, actual demand of 10,200 misses those estimates by +200 and −1,800 using actual minus forecast. Keep both comparisons. The event revision first available on July 8 can inform the next decision. Keep it out of the June 28 forecast. Compare bias at the lead times when you actually have to commit.

## Run the meeting in the order of the report

1. **Corrections.** Start with our own. Don't spend the hour arguing about a number we've withdrawn.
2. **Decisions due before the next review.** Take the earliest deadline first. Ask the owner for a decision or a date when they can give one.
3. **Exceptions.** Look for persistent forecast errors, shrinking room after a failure and agreements we may already be too late to replace.
4. **Portfolio.** Keep cash, committed spend and attributed cost separate. Put AI consumption beside the useful work it produced.
5. **Unfinished work.** Which decision is waiting on a measurement or an overdue investigation? What's holding it up?
6. **Read back the record.** Include refusals, conditions, what would reopen a decision and when to expect the next estimate.

Track demand that queued or was rejected, completed work at required quality, usable capacity before and after failure, dated assumptions and commercial obligations. Keep cash, attribution and commitments separate. Include useful work delivered by AI services alongside consumption.

## Record the decision and its expiration

A capacity decision record can adapt the architecture record Michael Nygard proposed.[^ch22_adr] Add the date after which the record stops being true and the people whose commitments it changes. This constructed example updates launch decision D-001.

**Observation.** The first-stage peak reached 12,800 requests per second, against a baseline of 10,000 and a staged estimate of 12,000. Operations has not yet confirmed that the request mix stayed within the tested basis of 250 per worker; every capacity figure below depends on that check.

**Remaining room.** Four groups of 18 support (72 − 18) × 250 = 13,500 after losing a group: 700 above the observed peak, and less than the 800 by which the adjusted forecast just missed. Each of the 54 surviving workers would carry 12,800 ÷ 54 ≈ 237 requests per second, about 95 percent of the tested rate.

**Deadline.** The transfer ends at the start of day 32; the new group is estimated to be qualified on day 42. The next review meets after day 32, so this one settles the ten-day gap or sets an earlier date for settling it, with time left for the batch owner to plan.

**Options for days 32 to 42.**

- *Extend the transfer to day 42.* Attribution rises from $9,600 to $12,800 (Chapter 18), with no additional enterprise cash; batch waits ten more days. Needs the batch owner's agreement and a catch-up plan.
- *Return the workers on day 32.* Degraded capacity falls to (64 − 16) × 250 = 12,000, so a group failure during a peak like the last one would leave us 800 short. Needs the responsible executive to accept that exposure for up to ten days.
- *Keep first-stage demand below 12,000 until day 42.* Needs Product and the business owner to narrow the audience or defer the heaviest operations, which current users will notice.
- *Qualify another source before day 32.* Needs the supply owner, Finance, and evidence that it can be ready in time.

A slip to day 70 needs a fresh decision. That would leave 70 − 32 = 38 days to cover and bring the whole loan to 70 − 2 = 68 days at 8 × $40 × 68 = $21,760.

**Recommendation.** Ask for ten more days if batch can still meet its deadlines. Otherwise narrow the first stage and take any remaining shortfall to the executive who can accept it.

**Next stage.** Wait for the new group to qualify. Product now expects 10,000 + 4,500 = 14,500 requests per second, 1,000 more than we can serve after a failure even with the loan. With the fifth group we'd have 16,000 − 14,500 = 1,500 to spare, down from the 2,000 we expected.

**Authority and status.** The batch owner decides the extension, Product and the business owner decide scope, the responsible executive decides whether to accept the exposure, and Finance owns the spending, including the new group's $640 a day. The record stays *proposed* until they decide, and it keeps any refusal or condition; the capacity lead does not mark the plan agreed merely because an option has been calculated.

**Reopen if** a daily peak exceeds 12,800, the supply date moves past day 42, operations finds the request mix outside the tested basis, the batch catch-up plan fails, or Product wants the next stage before the new group is qualified.

## Reopen decisions before the next meeting

I have argued for setting escalation thresholds before the fiscal year begins rather than negotiating them while a team is over budget,[^ch22_thresholds] and the FinOps Foundation's Forecasting capability asks for variance thresholds and notification when one is crossed.[^ch22_finops_forecasting] For capacity, I would express the threshold in the unit of the decision and start from our own recent misses: when the room left under the stated failure is smaller than the latest forecast error at the decision's horizon, as 700 is smaller than 800 here, the decision comes back now.

If Operations sees a peak above 12,800, it should know whom to call that working day. The capacity lead can bring the people needed for that decision back together and tell the wider group what happened at the next review. When the same notice goes out every week, ask what anyone did differently last time. If it has never gone out, try to establish whether it would reach the right person when something changes.

Check how many decisions arrive while options are still open, how long it takes to act on new evidence, and which items keep coming back unanswered. Put forecast corrections and new evidence in front of everyone who saw the earlier report.

## Rehearse with a changed assumption

Run the dated supply, no-loan, and 230 requests/s worker experiments in [the companion's experiment guide](experiments.md). Write a fresh recommendation and name the people who would have to agree. The report's recommendation text stays as written while the inputs change.

[^ch22_preread]: Tim O'Brien, [“Stop Turning FinOps Into Marketing”](https://medium.com/@tobrien/finops-anti-pattern-the-pre-read-meeting-277d82210763), Medium, September 27, 2025; the URL preserves the essay's earlier title, “FinOps Anti-pattern: The ‘Pre-read’ Meeting.” Adapts the essay's recurring observation of one-sided pre-read meetings and its recommendation of a single, regular report. Advance factual review is distinguished from tailoring evidence to a conclusion; no particular meeting or executive is described.

[^ch22_adr]: Michael Nygard, [“Documenting Architecture Decisions”](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions), Cognitect blog, November 15, 2011, accessed October 3, 2026. Proposes short records with title, context, decision, status, and consequences, keeping reversed decisions marked as superseded. The expiry date and named commitments are this chapter's adaptation.

[^ch22_thresholds]: Tim O'Brien, [“Stop Turning FinOps Into Marketing”](https://medium.com/@tobrien/finops-anti-pattern-the-pre-read-meeting-277d82210763), Medium, September 27, 2025, section “Agree on Conditions for Success.” The essay concerns cloud-spend reviews; applying advance thresholds to capacity triggers is this chapter's extension.

[^ch22_finops_forecasting]: FinOps Foundation, [“Forecasting”](https://www.finops.org/framework/capabilities/forecasting/), FinOps Framework capability, accessed October 3, 2026. Lists variance thresholds among the forecast parameters to define, describes a regular review of thresholds and trends with stakeholder teams, and counts notification when a variance threshold is exceeded among its measures of success. Its “Shifting Left” guidance likewise treats a pre-decision estimate as a forecast with its own accuracy record. Its accuracy rate is (forecast − actual) ÷ forecast, the opposite sign to this book's actual-minus-forecast error. The capability addresses spend and usage forecasts; a threshold expressed as room under a failure condition is the author's proposal.
