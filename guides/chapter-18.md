# Chapter 18 · Count what survives and when it is ready

Use this guide to evaluate a proposed reserve or loan against the failure, workload and return date it needs to cover. The web-worker calculations are from the book’s constructed portfolio.

## Measure degraded capacity

Test the required workload and quality in normal operation and after losing the largest group that could fail together. Confirm that the survivors can receive the work. For the example, multiply surviving workers by the tested 250 requests per worker per second.

| Configuration | Normal (requests/s) | After losing the largest group (requests/s) | Peak-use ceiling |
|---|---:|---:|---:|
| 64 workers, four groups of 16 | 16,000 | 12,000 | 75% |
| 72 workers, four groups of 18 | 18,000 | 13,500 | 75% |
| 72 workers, one group of 24 and three of 16 | 18,000 | 12,000 | 66.7% |
| 80 workers, four groups of 20 | 20,000 | 15,000 | 75% |
| 80 workers, five groups of 16 | 20,000 | 16,000 | 80% |

The constructed portfolio assumes these rates were tested in each configuration and that a lost group's traffic spreads evenly over the survivors; adding workers to a real system does not establish a proportional increase in throughput. The eighty-worker rows are future configurations that need new supply and the batch workers' return; the last also needs a qualified fifth group.

The baseline peak takes 10,000 ÷ 16,000 = 62.5 percent of modeled normal throughput. The one-group failure promise limits that pool to 48 ÷ 64 = 75 percent, so only 12.5 percentage points are available for growth. With equal independent groups, subtract one group to calculate the limit. AWS describes using initially running capacity to avoid dependence on instance launches during a failure.[^ch18_static_stability]

Azure's on-demand capacity reservation is one way to secure the compute portion of that path. A reservation holds a quantity of one VM size in a region or availability zone, under a capacity SLA, and a VM uses it only by naming the reservation's group. In a region with availability zones, a group created without zones goes into a zone Azure selects;[^ch18_azure_reserve] if that zone fails, the hold fails with it. In a recovery plan, I would put the reservation's status and zone beside the tested time to start the service. We have paid to hold compute; the specialists still need to show that data, networking, and application startup meet the recovery deadline.

## Price the loan and put it on the calendar

Begin attribution on day 2 after preparation and testing. The original return is the start of day 32. The earliest modeled replacement is ready on day 42.

| Loan runs to the start of | Days from day 2 | Worker-days | Attributed to the web service | Beyond the original loan |
|---|---:|---:|---:|---:|
| Day 32, as agreed | 30 | 8 × 30 = 240 | 240 × $40 = $9,600 | — |
| Day 42, expected supply | 40 | 8 × 40 = 320 | 320 × $40 = $12,800 | 10 days, $3,200 |
| Day 70, delayed supply | 68 | 8 × 68 = 544 | 544 × $40 = $21,760 | 38 days, $12,160 |

Finance can move these charges from the batch budget to the web service's without increasing what the enterprise pays for the eight workers. But an extension to day 70 takes away another 544 − 240 = 304 worker-days that the batch owner was counting on. I'd ask what work would wait and who needs it before assuming that moving the charge settles the matter.

Work backward from the return date to the deadline for qualifying another source or asking Product to reduce the rollout. Confirm which batch deadlines any extension would move. The additional attribution and the reduction in capacity available to the lender are different effects. Use [the portfolio experiments](experiments.md) to test a later arrival and weaker workers.

## Record who can call for the reserve

Here's what I'd want someone deciding on the loan to find without reconstructing months of email. The two columns overlap. Two of the eight borrowed workers now count toward the larger failure allowance, so adding the dollar figures would count them twice.

| Entry | Failure allowance | Borrowed batch workers |
|---|---|---|
| Protects | The service at tested quality after losing any one group | Room for the staged launch while the loan lasts |
| Quantity | 16 workers, 4,000 requests/s (18 and 4,500 during the loan) | 8 workers, two per group |
| Readiness | Running in every group; nothing to launch during the event | From day 2, after preparation and testing |
| Payer | Web service. $640 a day normally, 18 × $40 = $720 during the loan. | Already paid for; $320 a day of attribution moves to web |
| Who may use it | The web service only; lending it changes the promise | The web service, from day 2 up to the start of day 32 |
| Who may release it | The responsible business executive, by changing the promise | The batch owner; renewal needs a new agreement |
| Review or end | The promise, group layout, tested rate, or demand changes | Return at the start of day 32 unless batch agrees to extend; review sooner if the supply date changes |

For a shared Azure reservation, verify who can deallocate the consumer’s VMs. As of October 2026 the preview documentation says the owner's administrators lack that authority by default.[^ch18_azure_share]

Confirm who can make the decision when two services share one pool. Test a shared failure that produces both claims at once. If the reserve is loaned for another purpose, test how quickly it can be returned to its original work.

## Decide whether to pay for a test before releasing capacity

Sometimes the specialist's honest answer is that we do not yet know enough to release the capacity safely. A table rewrite such as PostgreSQL's `VACUUM FULL` needs room for a second copy until it finishes, as the [Chapter 12 companion guide](chapter-12.md) explains, and the measurements may have missed the last time anyone ran one. An AI retrieval index may need rebuilding while the service keeps answering customers, and nobody has measured how long that takes under load. The report can show an idle resource and still omit the operation that gives it a purpose.

The investigation can cut either way. The companion's constructed index must be rebuilt within thirty minutes, twenty of them available for compute. At an assumed 20,000 records per worker-minute, 12 million records need 12,000,000 ÷ (20,000 × 20) = 30 qualified workers; the sixteen available would process 16 × 20,000 × 20 = 6,400,000 in the window, barely half. If those sixteen look idle on a cost report, the report has the question backward, and only a measurement of the real rate under serving load will tell us how far short the hold is.

I would hold the workers long enough for a funded test of rebuild speed under load, with someone responsible for bringing back the result and a date when we'd decide. The holding charge belongs in that decision. If the test will cost more than the choice is worth, the owner can pay to keep the workers or accept the risk of a longer rebuild. We should still be able to say which choice they made.

Record the company's decision, the test cost and the date the result is due. Put the later effects of release next to the amount the budget can see immediately, the distinction Bastiat made in his 1850 essay.[^ch18_bastiat]

[^ch18_static_stability]: Becky Weiss and Mike Furr, [“Static stability using Availability Zones”](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/), Amazon Builders' Library, December 2019, accessed October 3, 2026. Supports the 66 percent figure for three-zone stateless fleets and the recovery path's dependence on the control plane and on configuration, discovery, and credential systems. A vendor's account of its own internal services, not any customer's.

[^ch18_azure_reserve]: Microsoft Learn, [“On-demand capacity reservation in Azure”](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview), checked October 4, 2026. Vendor documentation. Supports regional or zonal scope, the capacity SLA, explicit VM association, and Azure's zone choice for a group created without zones. Supported VM series and deployment types are limited; Spot VMs, dedicated hosts, and availability sets are excluded.

[^ch18_azure_share]: Microsoft Learn, [“Share a Capacity Reservation Group (Preview)”](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-group-share), checked October 4, 2026. Supports the suggested reuse of disaster-recovery capacity by development, test, and job-oriented workloads and the owner's default inability to modify consumers' VMs. Preview terms may change; one listed limitation is that scale-set VMs in a shared group cannot be reprovisioned during a zone outage.

[^ch18_bastiat]: Frédéric Bastiat, [“What Is Seen and What Is Not Seen”](https://www.econlib.org/library/Bastiat/basEss1.html) (July 1850), in *Selected Essays on Political Economy*, trans. Seymour Cain, ed. George B. de Huszar (Irvington-on-Hudson, NY: Foundation for Economic Education, 1995), chap. 1, Library of Economics and Liberty, checked October 4, 2026. In Cain's translation: “There is only one difference between a bad economist and a good one: the bad economist confines himself to the visible effect; the good economist takes into account both the effect that can be seen and those effects that must be foreseen.”
