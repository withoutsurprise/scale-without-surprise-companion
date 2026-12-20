# Chapter 23 · Test a commitment against the work that could leave

Start with each sizeable agreement, the spending that qualifies, and the work a team can move before the agreement ends. The examples use ten copies of each cost line from Volume I, Chapter 1 at the same unit rate and funding arrangement.

## Price the portfolio and test more than one kind of growth

| Work supported | Thirty-day modeled cost |
|---|---:|
| Data platforms | $1,200,000 |
| AI support assistant | $1,000,000 |
| Transaction-facing web workers | $768,000 |
| Shared platform hosting many small applications | $600,000 |
| Shared network, observation, and support | $396,000 |
| Legacy system being retired | $240,000 |
| New system replacing it | $180,000 |
| Deferrable batch workers | $96,000 |
| **Total** | **$4,480,000** |

At that rate we'd spend $4,480,000 ÷ 30 × 365 = $54,506,667, about $54.5 million a year. Twelve thirty-day bills would give us only $53.76 million. The difference is five days of spending.

Multiplying by ten was a little too easy. The eighty batch workers we can lend the web team now move 80 × $40 × 30 = $96,000 between budgets, but I still have only eight lines to explain. Growing by adding products gives you new people to talk to, new accounts and agreements, and a new set of dates on which the answer to a question can change.

Even the easy multiplication raises a design question. Our web service now has 640 workers at 640 × $40 × 30 = $768,000. If we keep four equal groups we have to allow for the loss of 160 workers, a quarter of the pool at $768,000 ÷ 4 = $192,000 every thirty days. Could we arrange eight independent groups of eighty and cut the allowance to an eighth? I'd have Operations price the extra placements and data paths, and check what could still take two groups down together.

Multiplying a workload by ten also multiplies its swings by ten. Adding workloads that get busy at different times can give the buyer a steadier total, as Chapter 15 argued. Suppose the workloads have the same average and variation, and every pair has the same correlation. For 100 independent workloads, the variation relative to average demand is $\sqrt{1/100} = 0.10$ times the variation of one. Give the pairs a correlation of 0.25 and it becomes $\sqrt{0.25 + 0.75/100}$, or about 0.51 times the variation of one, with a lower limit of 0.50 no matter how many we add.

Our largest lines answer to the same customers, promotions, and holidays. I would expect them to move together and would offer a supplier a lower minimum than I would for an equally large but more varied book of business. Microsoft counts data centers that "aggregate diverse customer, geographic, and application demand patterns" among its economies of scale.[^ch23_provider_scale] Our enterprise may grow considerably while still being tied to the fortunes of one business cycle.

Keep growth by expansion of the same work distinct from growth by adding workloads. Check whether peaks move together before using the larger portfolio to justify a higher minimum.

## Identify the biggest movable line

In the constructed portfolio, Provider B carries $2,080,000 of the thirty-day bill, about 46 percent, and the AI assistant accounts for $1,000,000 of that, about 48 percent of Provider B. That concentration is the source of our negotiating position with Provider B, and of the hardest commitment decision in the ledger.

| Provider B | Annual cost in millions of dollars |
|---|---:|
| All work | 2.08 ÷ 30 × 365 ≈ 25.3 |
| Model access that could move | 0.80 ÷ 30 × 365 ≈ 9.7 |
| Remaining after a switch | 25.3 − 9.7 ≈ 15.6 |

For a proposed minimum, calculate the shortfall after a switch as the minimum minus $15.6 million, floored at zero. This assumes all remaining spend qualifies and stays with Provider B. Add the shortfall to the cost of the new model before comparing offers.

Map who chooses the model and who can renegotiate. Verify whether alternative spending qualifies under the current agreement, including eligible Marketplace offers for Microsoft's consumption commitment.[^ch23_macc] Price the same proposal with and without the $9.7 million annual model spend. Chapter 20’s [take-or-pay comparison](chapter-20.md) gives the method.

## Build an obligation register

| Obligation | At ten times the bill | What it secures | What it leaves open |
|---|---|---|---|
| Committed-use agreement on the web workers, Provider A | Half the pool's cost, $384,000 per thirty days | A rate on committed usage | Workers in the right failure groups |
| Commitments behind the data platforms | Their $720,000 floor | Usually a price, not held nodes | Recovery capacity; the price after the term |
| Model-access subscriptions and API commitments | Most of the assistant's $880,000 floor | Access on agreed terms | Throughput in the busy interval |
| Private data-center equipment and its refresh | The facility's $972,000 | Machines the organization controls | Refresh timing; the facility's power and space |
| Provider A's retirement of the legacy machine types | The $240,000 legacy environment | Nothing; it removes an option | The date the old environment must be gone |
| Modernization program funding | Both migration environments, $420,000 | Funding until the program ends | An operating budget for the new system |

Don't add that column. The same charge can sit under several promises. Start with the $2,815,000 in fixed or committed charges every thirty days and trace each one back to an agreement. Where the trail ends, ask who can renegotiate, who knows whether the work will stay and whose budget pays for a shortfall.

Look at what the data team gets for that $720,000 floor. If the commitments work like Azure SQL Database reservations, they buy a discounted price. Microsoft's documentation leaves the infrastructure unallocated and unguaranteed, and the databases return to pay-as-you-go prices when the reservation expires.[^ch23_sql] The team still has to arrange capacity for recovery. Chapter 20's comparison of agreements applies here, as does the distinction in Volume I, Chapter 7 between paying to reserve model throughput and promising to spend a certain amount on it.

The Azure portal and APIs can tell a billing administrator how much of a consumption commitment is left and when it expires, with the warnings described in the [Chapter 20 companion guide](chapter-20.md).[^ch23_macc] To find out whether the money will be spent, you still have to talk to people choosing the next model or the migration date. Finance also needs to know when it will have to pay. The thirty-day rate smooths over a reservation paid up front or monthly,[^ch23_sql] a capital purchase to refresh equipment, and a shortfall charge after a missed milestone.

For a three-period delay, distinguish the total overlap bill ($420,000 × 3 = $1.26 million) from the extra cost over running the replacement alone ($240,000 × 3 = $720,000 before other transition costs). Confirm which budget covers the replacement’s $180,000 every thirty days when program funding ends.

For each agreement record scope, held capacity if any, locations and supported configurations, rate and minimum, expiry or milestone, payment timing, drawdown, business owner, negotiation rights, and the workload decisions that could change it. Keep linked contract identifiers on a single charge when multiple deals apply. FOCUS provides fields for this.[^ch23_focus] Compare the prepared capacity with the supplier's actual hold and leave time for the work that still has to happen.

The FinOps Foundation describes a pattern in which multiple teams with their own budgets buy commitments without coordination.[^ch23_rate] Bring the people with authority to move the workload into the renewal discussion before using the existing run rate as a purchasing floor.

[^ch23_provider_scale]: Microsoft Corporation, [Form 10-K for the fiscal year ended June 30, 2026](https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm), filed July 29, 2026, Part I, Item 1, checked October 4, 2026. Lists the aggregation of diverse customer, geographic, and application demand patterns among three economies of scale. The company's description of its business, not a measurement of the effect.

[^ch23_macc]: Microsoft Learn, [“Track your Microsoft Azure Consumption Commitment (MACC)”](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/track-consumption-commitment), checked October 4, 2026. Definition; drawdown by eligible Azure services and Marketplace offers; optional milestones; shortfall charges, as Azure prepayment credit, for an unmet milestone or final balance; portal and REST API tracking; and alerts to billing account administrators 90, 60, and 30 days before an unmet commitment or milestone ends. Portal tracking covers direct Microsoft Customer Agreement and Enterprise Agreement customers only. Other providers' commitments differ, and the customer's own agreement governs.

[^ch23_sql]: Microsoft Learn, [“Save on compute costs with Azure Reservations: Azure SQL Database & SQL Managed Instance”](https://learn.microsoft.com/en-us/azure/azure-sql/database/reservations-discount-overview), checked October 3, 2026. A discounted price that does not pre-allocate or guarantee infrastructure; one- or three-year terms; no automatic renewal, with pay-as-you-go pricing afterward; up-front or monthly payment. One provider's product; Chapter 1's providers are generic.

[^ch23_focus]: FinOps Foundation, FOCUS Specification 1.4, [“Contract Applied”](https://focus.finops.org/docs/specification/v1-4/columns/cost-and-usage/contract-applied/), checked October 4, 2026. One charge associated with one or more contract commitments, with the applied amount in the billing currency or as a quantity in a stated unit. Version 1.4 was ratified on June 4, 2026, according to Shawn Alpay and Matt Cowsert, [“Introducing FOCUS 1.4”](https://www.finops.org/insights/introducing-focus-1-4/), June 10, 2026, checked October 3, 2026. The data exists only where a provider's exports supply it.

[^ch23_rate]: FinOps Foundation, [“Rate Optimization”](https://www.finops.org/framework/capabilities/rate-optimization/), FinOps Framework capability, checked October 4, 2026. The Crawl-stage description quoted in the text. Practitioner guidance, not measured results.
