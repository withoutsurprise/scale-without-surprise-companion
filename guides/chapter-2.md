# Chapter 2 · Size a service promise and compare supply

Use this guide before agreeing to a service promise or paying for reserve supply. Bring the offered workload, response-time and error limits, placement and dependencies, dates, and quoted terms.

## Calculate what remains after a failure

In the constructed web service, each worker serves 250 requests per second at p95 ≤ 200 milliseconds and errors ≤ 0.1 percent of offered requests, measured with the full configurations at the proposed workload mix.

| Configuration | Workers surviving the modeled failure | Capacity after the failure | Margin against a full rollout of 14,000 requests/s |
|---|---:|---:|---:|
| Four independent groups of 16, one group lost | 64 − 16 = 48 | 48 × 250 = 12,000 | −2,000 |
| Two of the four groups share the failed zone | 64 − 32 = 32 | 32 × 250 = 8,000 | −6,000 |
| Five independent groups of 16, one group lost | 80 − 16 = 64 | 64 × 250 = 16,000 | +2,000 |

Draw the dependency boundary from the actual deployment. Most zone-enabled Azure regions had three availability zones in the October 2026 region list. A service may use only some of its region’s zones.[^ch02_azure_zones] Check shared storage, data access and control dependencies as well as placement. Keep normal and degraded margins separate. Check offered and completed rates alongside timeouts and queue growth. A changed mix requires another test.

## Put release and readiness dates next to the money

In the last row, allow six weeks for delivery, configuration and testing before counting the additional group. Track quota and allocation separately. Valid Azure quota can coexist with a regional or zonal allocation failure.[^ch02_quota] Qualify an alternate location or configuration under the same service objective before counting it as a fallback.

For each reservation, write down the exact size, location, dates, ready date, minimum billable period, price, cancellation rule, and what the supplier promises to allocate. Multiply billable hours by units and effective hourly rate, then add setup and applicable idle charges. At a 30 percent discount for 24 paid hours and 12 useful hours, the effective price is 0.70 × 24 ÷ 12 = 1.40 times on-demand. The break-even usage is 70 percent of paid hours before setup or migration expense.

As checked in October 2026, Azure on-demand capacity reservations charged for unused instances and depended on available supply and eligible sizes.[^ch02_azure_cr] AWS Capacity Blocks were paid up front, had fixed windows of at least a day, and could not be cancelled.[^ch02_aws_cb] Check current availability and terms when pricing a decision.

For ownership, include shift coverage, a recovery test at the required scale, the cost of spare hardware, and lead time to replace or expand it. Price any external burst arrangement and confirm it can serve the workload by the date. Give the operator and the spending owner the same comparison.

[^ch02_azure_zones]: Microsoft Learn, [“What are Azure Availability Zones?”](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview), checked October 3, 2026, and [“List of Azure regions”](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-region-support), checked October 4, 2026. The region list shows three zones for every zone-enabled region except East US 2, which has four. It distinguishes the zones in a region, the zones a service uses, and the number of instances or replicas. The book’s failure groups are synthetic.

[^ch02_quota]: Microsoft Learn, [“Check vCPU quotas”](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas), checked October 3, 2026. Defines quota as a subscription’s permission to deploy and capacity as the compute available in a region or zone, says a deployment with sufficient quota can still fail for lack of capacity, and suggests a different size, zone, or region, or an on-demand capacity reservation.

[^ch02_azure_cr]: Microsoft Learn, [“On-demand capacity reservation in Azure”](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview), checked October 3, 2026. A reservation is priced at its VM size’s rate and billed whether or not it is used; reserved-instance and savings-plan discounts can apply to it. Creation fails without available capacity, and ND-series and NCads H100 v5-series sizes are listed as unsupported. The 100-GPU provider conversation in the preceding paragraph is the author’s recollection, paraphrased, with the provider unnamed.

[^ch02_aws_cb]: Amazon Web Services, [“Reserve GPU instances for ML workloads — Amazon EC2 Capacity Blocks for ML”](https://aws.amazon.com/ec2/capacityblocks) and the EC2 user guide’s [Capacity Blocks for ML pages](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html), checked October 3, 2026. A block holds up to 64 instances for one day to 182 days, starting up to eight weeks out; its price depends on supply and demand at purchase, is charged up front, and gets no Savings Plans or Reserved Instance discount; cancellations aren’t allowed. Vendor documentation, not an independent assessment of availability.
