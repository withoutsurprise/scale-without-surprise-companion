# Chapter 13 · Measuring the return on an infrastructure change

The website uses constant demand and constructed costs. Replace the volume, service requirements, negotiated rates, and end dates with the terms that apply to your workload.

## Define the unit and the cost boundary

Count each completed customer transaction once. Keep failed work, retries, and copies in the cost records. The FinOps Foundation distinguishes resource-efficiency units from business units.[^ch13_finops]

| Input | Calculation |
|---|---|
| Annual computing spend | $30 million ÷ 300 million transactions = $0.10 per transaction |
| Load balancing | $1.5 million ÷ 300 million = $0.005 per transaction and five percent of computing spend |

Use the allocation to explain existing costs. Estimate marginal cost from the components that change with demand. For Azure Application Gateway v2, identify the minimum paid instance count and the largest of the measured connection, throughput, or compute requirements.[^ch13_appgw] Keep the negotiated rate, reporting period, architecture, allocation rule, and treatment of credits with the result.

For an Azure reservation, reconcile the purchase in Actual Cost with the used and unused portions in Amortized Cost. FOCUS exports carry billing and effective measures as `BilledCost` and `EffectiveCost`. Assign any unused commitment to the responsible owner before comparing unit costs.[^ch13_azure_amortized]

## Build the transition cost schedule

| Phase | Monthly cost | Outcomes | Cost per outcome |
|---|---:|---:|---:|
| Old system | $2.5 million | 25 million | $0.10 |
| Full overlap | $4.5 million | 25 million | $0.18 |
| Replacement alone | $2 million | 25 million | $0.08 |

| Scenario | Increment versus keeping the old service | Saving per month after old charges stop | Cash payback from start |
|---|---:|---:|---:|
| Four months of overlap | 4 × $2 million + $1 million = $9 million | $0.5 million | 4 + 9 ÷ 0.5 = 22 months |
| Five months of overlap | 5 × $2 million + $1 million = $11 million | $0.5 million | 5 + 11 ÷ 0.5 = 27 months |

Month five costs $4.5 million during overlap versus $2 million in the original plan. If the replacement ultimately costs $2.25 million per month, its monthly saving is $0.25 million. At the planned $9 million transition cost, payback after cutover would be $9 million ÷ $0.25 million = 36 months. Reprice the overlap separately if that higher replacement charge starts before cutover.

List termination dates for services and commitments. Add any archives, replay, or migration work that still needs funding. The payback above measures cash. Record the accounting view with Finance, particularly for implementation costs that may receive different treatment under US GAAP and IFRS.[^ch13_capitalization]

## Log the benefit against the baseline

| Benefit | Evidence |
|---|---|
| Reduced expenditure | A charge or obligation fell against the prior baseline |
| Avoided purchase | An order supported by the forecast is no longer needed |
| Released capacity | Another workload can use the resource |
| Shifted cost | The charge moved to a different owner |
| Improved service | An outcome improved against an explicit target |

Track each improvement once in the total, with all contributing teams attached. Microsoft’s estimated reservation saving uses a pay-as-you-go comparison and includes the unused part of the reservation. Keep that measure with cost avoidance unless there is a separately evidenced reduction from the prior baseline.[^ch13_finops_avoidance][^ch13_azure_savings]

## Compare the cost of operating both options

At 14 cents per cloud hour or 5 cents for owned equipment, the apparent saving is (14 − 5) ÷ 14 ≈ 64 percent. Reserve 20 out of 100 racks and the owned cost becomes 5 ÷ 0.8 = 6.25 cents per usable hour. If staff account for half the full cost, it becomes 6.25 ÷ 0.5 = 12.5 cents. At a 55 percent staff share it is 6.25 ÷ 0.45 ≈ 13.9 cents.

Quote any dedicated on-call rotation separately. The Google SRE book derives a minimum of eight engineers for a single-site primary and secondary rotation.[^ch13_sre_oncall] At $240,000 each, eight people cost $1.92 million, enough to turn $1.5 million of infrastructure savings into a $420,000 loss in this example. Use the agreed staffing model, actual cash schedule, and hardware replacement overlap in your estimate.

## Keep a decision record

| Item | Website migration (hypothetical) |
|---|---|
| Outcome and unit | Completed transactions, counted once: 25 million a month |
| Spend today | $2.5 million a month for computing, amortized view |
| Proposed steady state | $2 million a month for the same outcomes and obligations |
| Cost of getting there | (4 × $2 million) + $1 million = $9 million in cash; Finance confirms any capitalized share |
| Benefit | Reduced expenditure of $0.5 million a month at run rate from cutover, realized as old charges and commitments end |
| Payback | 18 months after cutover, 22 from the start; each month of slip moves breakeven five months |
| Assumptions to test | Constant demand, the replacement's cost at production volume, and the length of the overlap |
| Owners and reviews | Application, platform, data, and Finance owners; review at cutover and six months later |

[^ch13_finops]: FinOps Foundation, [“Unit Economics”](https://www.finops.org/framework/capabilities/unit-economics/), FinOps Framework capability, checked October 4, 2026. Relates technology spending to the value it creates and divides unit metrics into resource-efficiency and business categories, with the examples quoted here. The website and migration examples are hypothetical.

[^ch13_appgw]: Microsoft Learn, [“Understanding pricing – Azure Application Gateway”](https://learn.microsoft.com/en-us/azure/application-gateway/understanding-pricing), accessed October 3, 2026. For the v2 SKUs: a fixed hourly charge; capacity units reserved by the minimum instance count and billed regardless of use; capacity units counted by the highest of persistent connections, throughput, and compute. Using it to separate average from marginal cost is the author's application.

[^ch13_azure_amortized]: Microsoft Learn, [“Understand Azure reservations usage for Enterprise Agreement and Microsoft Customer Agreement”](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/understand-reserved-instance-usage-ea) and [“View amortized benefit costs”](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/view-amortized-costs), accessed October 3, 2026. Documents Actual Cost, Amortized Cost, and unused reservation charges. The choice of unit-cost boundary is the author's application.

[^ch13_capitalization]: Financial Accounting Standards Board, [Accounting Standards Update 2018-15](https://fasb.org/page/ShowPdf?path=ASU+2018-15.pdf), August 2018 (internal-use software rules applied to implementation costs in a cloud service contract); IFRS Interpretations Committee, [“Configuration or Customisation Costs in a Cloud Computing Arrangement (IAS 38)”](https://www.ifrs.org/content/dam/ifrs/supporting-implementation/agenda-decisions/2021/configuration-or-customisation-costs-in-a-cloud-computing-arrangement-mar-21.pdf), agenda decision, March 2021 (a customer often cannot recognize an asset for configuring a supplier's software). Both accessed October 3, 2026. Orientation for a conversation with Finance, not accounting advice.

[^ch13_finops_avoidance]: FinOps Foundation, [“Unit Economics”](https://www.finops.org/framework/capabilities/unit-economics/), checked October 4, 2026. Lists “Separate avoidance, savings, and cost reduction measurements” among the FinOps practitioner's activities. The five benefit names and their definitions here are the author's.

[^ch13_azure_savings]: Microsoft Learn, [“Understand Azure reservations usage for Enterprise Agreement and Microsoft Customer Agreement”](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/understand-reserved-instance-usage-ea), “Determine reservation savings,” accessed October 3, 2026. Estimates savings as pay-as-you-go cost minus reservation cost, including the unused portion. Classifying the result as cost avoidance is the author's interpretation.

[^ch13_sre_oncall]: Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, eds., *Site Reliability Engineering* (O'Reilly, 2016), [Chapter 11, “Being On-Call”](https://sre.google/sre-book/being-on-call/), by Andrea Spadaccini, checked October 4, 2026. Derives the eight-engineer single-site minimum from a 25 percent on-call limit, primary and secondary coverage, and week-long shifts, and cautions that the approach might not be immediately applicable to all contexts. The $1.5 million proposal is hypothetical.
