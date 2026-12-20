# Chapter 16 · Keep customer demand in one plan

Use this guide to decide which customers need your time, record business information before it goes stale, and check that separate forecasts describe distinct work. The worked numbers use the companion’s constructed web-worker pool. Apply the same reasoning to other constrained resources using their own units, service requirements, and replenishment times.

## Decide which relationships you can maintain

For each constrained pool, name the busy interval, service requirement, qualified supply and time to obtain more. Rank consumers by contribution to that constraint. Consider predictable demand, how serious a shortfall would be, and whether several consumers will move together. It can help to start with ABC/XYZ inventory segmentation, using concentration and predictability as separate questions.[^ch16_abc] A seasonal service can look volatile in a monthly summary while being easy to forecast at the operating interval. Compare errors against a simple matching-day forecast at the horizon of the decision. SAP’s documentation describes the option to remove trend and seasonality or to segment on forecast error.[^ch16_sap_xyz] Keep exceptions visible even when ranking by a few criteria.[^ch16_multicriteria]

| Treatment | Assign responsibility | Review trigger |
|---|---|---|
| Individual | A workload owner explains the evidence. A business owner explains plans and commitments. | New customer, changed work mix, dated launch or missed assumption |
| Cohort | A platform or cohort owner maintains membership, the aggregate baseline, and assumptions about shared changes. Member teams have a way to flag exceptions. | A common policy moves demand, a member grows materially, or an important workload becomes hard to see in the aggregate |
| Temporary investigation | One person answers the unresolved question before a purchase or customer promise becomes hard to change. Give the investigation an end date. | Resolve the question, extend with a new reason and deadline, or close and return the work to normal planning |

Use the people you have in the calculation. Three planners spending half of a twenty-day month have 3 × 20 × 0.5 = 30 person-days. At one day per individual forecast and two per cohort, twenty individual forecasts and three cohorts would use 26 days. Four days remain for exceptions. Substitute the effort you actually spend and decide which conversations you can sustain. When a project moves out of a cohort, adjust the cohort’s historical series so its forecast no longer includes that demand. Reverse the membership adjustment when the project comes back and give the cohort owner any open events. If a project hovers around a trigger, use a lower threshold for returning it, with a stated number of reviews before the move.

## Record a launch as it was understood at the time

The [event fixture](../examples/capacity_portfolio/fixtures/events.json) keeps two revisions of `E-ROLLOUT`. Use this record as a starting point for your own.

| Record | Worked example |
|---|---|
| Identity and date learned | Event `E-ROLLOUT`, revision 1, cause `customer-rollout-01`, known June 25, 2026 |
| Source and owner | Synthetic product launch discussion. The product lead can confirm the plan. |
| Work, pool, and unit | Web service, web-worker pool, requests per second at the tested request mix |
| Active and review dates | July 1 through August 31. Review by June 30. Last valid forecast date for revision 1 is July 7. |
| Conditional demand | Staged rollout adds 2,000 requests/s. Full rollout adds 4,000. The baseline includes none of the increment in this fixture. |
| Conditions and uncertainty | The rollout date holds, the tested request mix applies, and the transferred workers are qualified before expansion. The two cases are assumptions without probability weights. |

The June 28 forecast uses revision 1. The July 8 update raises the staged and full increments to 2,800 and 4,500. Keep both revisions, including who supplied the information and when it could have been used. When an estimate expires without confirmation, revisit it before letting it drive a purchase.

Reconcile proposals to the work behind them. Two registrations of the same expansion should use the same cause even if they came from different teams. The [model](../examples/capacity_portfolio/model.py) rejects overlapping entries with the same known cause for the same workload and target. People still have to recognize that two names may mean the same customer or work. The separate overlap calculation is `remaining increment = total increment − amount already in baseline`. If 1,000 of an expected 4,000 requests/s are already in the modeled history, add 3,000. Revisit that amount each time the baseline changes. Watch for the same problem when a group loses a member or a shared service appears in two demand totals.

## Put the alternatives in front of the people who can decide

Run these commands from the repository root with Python 3.9 or later. Choose a different output path if the one shown already contains work you need to keep.

```sh
python3 examples/capacity_portfolio/run.py --output /tmp/scale-chapter-16
python3 -m unittest discover -s examples/capacity_portfolio -p 'test_*.py'
```

Start in `report.md` with **What was known** and **Usable web capacity**. Look at the dated evidence and at demand, capacity after group loss, ready date, and return date together. The checked-in [sample report](../examples/capacity_portfolio/output/report.md) gives the same cases. The staged launch is 12,000 requests/s against 13,500 after a failure with eight qualified borrowed workers. The full launch is 14,000 against 13,500, a shortfall of 500. Without the loan, the full-launch shortfall is 2,000. The new group’s 16,000 is qualified capacity in the scenario only once it is ready. The original loan ends on day 32 and expected supply is day 42.

Ask Product to decide release scope and who gets access, Operations to confirm the service conditions under which it can launch, the batch owner to agree any deferral and catch-up, and Finance to confirm the funding and actual terms. Put any residual exposure and the choices that would avoid it before the executive who can change the promise. The example’s recommendation is written into its [portfolio fixture](../examples/capacity_portfolio/fixtures/portfolio.json). If you edit an assumption, check whether the stated proposal still makes sense.

## Close the review

Compare realized demand with the versions you actually used, separating individual forecasts from cohorts. Record membership changes, forecast bias, and whether each dated adjustment improved the comparison. Inspect both outcomes in the sample report. In the favorable case the staged estimate cut absolute error by 2,000 requests/s. In the delayed-launch case it increased absolute error by 1,600. Treat these as alternatives from the exercise.

Ask whether the miss led to a service shortfall, tied up supply, or required somebody to wait. Then clear stale adjustments, hand stabilized investigations back to their owners, and revise the meeting load if the forecasts you already rely on are going out of date.

[^ch16_abc]: Tim J. van Kampen, Renzo Akkerman, and Dirk Pieter van Donk, “SKU classification: a literature review and conceptual framework,” *International Journal of Operations & Production Management* 32, no. 7 (2012): 850–876, https://doi.org/10.1108/01443571211250112 (open-access version: https://orbit.dtu.dk/en/publications/sku-classification-a-literature-review-and-conceptual-framework), accessed October 3, 2026. Supports ABC as an early inventory classification built on Pareto, XYZ as classification by demand variability, and their implementation in SAP planning software. The usual origin citation is H. Ford Dickie, “ABC Inventory Analysis Shoots for Dollars, Not Pennies,” *Factory Management and Maintenance* 109 (July 1951): 92–94, describing practice at General Electric; it is not online and was not consulted directly.

[^ch16_multicriteria]: Benito E. Flores and D. Clay Whybark, “Multiple Criteria ABC Analysis,” *International Journal of Operations & Production Management* 6, no. 3 (1986): 38–46, https://doi.org/10.1108/eb054765, whose abstract presents ABC as a way to allocate scarce management time and proposes a joint-criteria matrix. The “special attention” observation is from their “Implementing multiple criteria ABC analysis,” *Journal of Operations Management* 7, no. 1–2 (1987): 79–85, https://doi.org/10.1016/0272-6963(87)90008-8, as summarized by van Kampen, Akkerman, and van Donk (2012), section 4.2. Both concern inventory; the computing treatments here are the author's.

[^ch16_sap_xyz]: SAP, “XYZ Segmentation,” SAP Integrated Business Planning documentation, version 2608, https://help.sap.com/docs/SAP_INTEGRATED_BUSINESS_PLANNING/feae3cea3cc549aaa9d9de7d363a83e6/457c0aeb10f245c08fe5d6c7b78825dd.html, accessed October 3, 2026. Vendor documentation: coefficient-of-variation segmentation, an option to remove trend and seasonality because they “indicate volatility despite often being predictable,” and segmentation on a forecast-error measure such as MAPE. Using the seasonal-naive benchmark's error is the author's adaptation.
