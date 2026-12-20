# Chapter 6 · Reconcile inventory, monitoring and the bill

Use this guide to reconcile what exists, what ran, and what cost money. Keep the export date, resource scope, identity permissions and time window with each result. Start with read-only access.

## Inventory the resources

Azure Resource Graph offers a different query interface, this time for finding resources. The following read-only query asks for virtual machines in the subscriptions visible under a management group, along with their location, size, tags, and reported power state:[^ch06_inventory]

```sh
az graph query \
  --management-groups YOUR_MANAGEMENT_GROUP_ID \
  --first 1000 --output json \
  --graph-query "
    Resources
    | where type =~ 'microsoft.compute/virtualmachines'
    | extend p = properties
    | project id, subscriptionId, location, zones, tags,
        vmSize = tostring(p.hardwareProfile.vmSize),
        powerState = tostring(p.extended.instanceView.powerState.code)
    | order by id asc" > vm-inventory.json
```

Replace the management-group placeholder and run with Azure CLI signed in and its Resource Graph extension installed. The first query returns up to 1,000 rows. Follow the documented paging procedure for larger inventories. Record the account’s visible subscriptions and the time of the query. Resource Graph can lag changes and silently omit resources outside the caller’s permissions.[^ch06_inventory] Use different type filters for other services. For scheduled read-only use, retain the actual query and raw response alongside any agent’s output.[^ch06_claude]

## Match metrics and charges to the work

Enable the detailed billing export if you are using Google Cloud with BigQuery, and confirm the services in scope actually include resource identifiers.[^ch06_bigquery] From Azure, choose Actual, Amortized or FOCUS export according to the question.[^ch06_billing] Choose one complete snapshot per period. If the export repeats the month to date, adding consecutive snapshots duplicates usage.

| Check | Test input | Expected result |
|---|---|---|
| Separate payment from usage | March payment of $36,000 for a 12-month commitment | $36,000 purchase in the payment view. $36,000 ÷ 12 = $3,000 of allocated cost for March under even amortization.[^ch06_focus_spec] |
| Preserve the bill across ownership joins | One $1,000 line and three ownership matches | Allocate by documented shares that sum to the source amount. An unweighted join would report 3 × $1,000 = $3,000. |
| Compare cost per unit on a common basis | Charges and completed work for the same scope | First sum charges to the workload and period. Divide by successful completions for that same workload and period. Reconcile the charge subtotal before using the quotient. |

Keep unassigned charges visible. Check currency, credits, adjustments and data freshness. Azure Monitor separates host metrics from measurements gathered by guest collection.[^ch06_metrics] Record which you have, whether guest collection is enabled and whether the measurement history covers the period under review.[^ch06_retention] Linux’s available-memory estimate includes reclaimable cache. Verify the database’s storage, latency and recovery behavior when testing a memory reduction.[^ch06_available_memory]

## Take a recommendation through a reversible trial

Read the advice’s sampling window, resource thresholds, and pricing assumptions. Azure Advisor’s savings estimate uses retail rates.[^ch06_recommender] Reprice under the actual agreement, accounting for what will happen to charges for existing commitments. For a resize, compare latency, errors, throughput and required recovery duration under the same demand. Specify a rollback condition, the person who can execute it, and which measurements or future changes reopen the decision. Keep the justification alongside the recommendation if it recurs.

## Follow the control from alert to action

In a test scope, provoke the alert and record when charges accrue, when the alert is evaluated, and what it reaches. Azure Budgets can notify or invoke an action group. Its budget object has no direct consumption stop.[^ch06_budgets] The Azure credit spending limit, AWS budget actions and Google Cloud spend caps differ in eligibility, permitted actions and timing.[^ch06_spending_limit][^ch06_other_caps] Test availability and reversal before authorizing an automated action.

For an autoscale event, record when the rule fired, desired capacity, any quota or allocation error, the number assigned, the number passing readiness, and when those workers served their first traffic.[^ch06_autoscale][^ch06_quota][^ch06_allocation] If you plan to hold supply, confirm the requested location is available and include reservation charges from creation.[^ch06_reservations] Compare these timestamps with the service objective and monitor the queue during the wait.

[^ch06_inventory]: Microsoft Learn, [“Overview of Azure Resource Graph”](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview), [“Work with large data sets”](https://learn.microsoft.com/en-us/azure/governance/resource-graph/concepts/work-with-data), [“Understand the query language”](https://learn.microsoft.com/en-us/azure/governance/resource-graph/concepts/query-language), and [“az graph”](https://learn.microsoft.com/en-us/cli/azure/graph#az-graph-query), checked October 4, 2026. Results are limited by permissions, can lag changes, and require pagination beyond the per-request limit. The power-state property follows Microsoft's [VM sample queries](https://learn.microsoft.com/en-us/azure/virtual-machines/resource-graph-samples). This query was checked against documentation, not run against a live account; `az graph` requires the Resource Graph CLI extension.

[^ch06_claude]: Anthropic, [“Run Claude Code programmatically”](https://docs.anthropic.com/en/docs/claude-code/headless), checked November 14, 2026. The documented non-interactive mode can be called from a script; access to cloud data and authority to make changes depend on the tools and permissions configured for the run.

[^ch06_bigquery]: Google Cloud, [“Export Cloud Billing data to BigQuery”](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery), checked November 14, 2026. Billing exports are enabled by type; detailed export includes resource-level data for supported services. BigQuery storage and analysis can incur charges. Data availability and history depend on export configuration.

[^ch06_billing]: Microsoft Learn, [“Tutorial - Create and manage Cost Management exports”](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports) and [“Cost Management dataset schema index”](https://learn.microsoft.com/en-us/azure/cost-management-billing/dataset-schema/schema-index), checked October 4, 2026. Actual, amortized and FOCUS datasets, per-run files, and the option to retain daily month-to-date export runs instead of overwriting them.

[^ch06_focus_spec]: FinOps Foundation, [FOCUS Specification](https://focus.finops.org/focus-specification/) and the version 1.2 [`EffectiveCost` definition](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec/blob/v1.2/specification/columns/effectivecost.md), checked October 4, 2026. A purchase covering future charges carries zero effective cost; the reservation example and even monthly allocation are constructed for illustration.

[^ch06_metrics]: Microsoft Learn, [“Monitor virtual machines with Azure Monitor”](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/monitor-virtual-machine) and [“Supported metrics - Microsoft.Compute/virtualMachines”](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-compute-virtualmachines-metrics), checked October 4, 2026. Host metrics and guest collection have different sources and configuration requirements.

[^ch06_retention]: Microsoft Learn, [“Metrics in Azure Monitor”](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/data-platform-metrics), checked October 4, 2026. Platform metrics have a 93-day retention period; moving or renaming a resource may affect its history.

[^ch06_available_memory]: Linux kernel documentation, [“The /proc Filesystem”](https://docs.kernel.org/filesystems/proc.html), checked October 4, 2026. `MemAvailable` is estimated from free memory and reclaimable resources including file caches; check a provider metric's own definition before treating it as equivalent.

[^ch06_recommender]: Microsoft Learn, [“Optimize virtual machine (VM) or virtual machine scale set (VMSS) spend by resizing or shutting down underutilized instances”](https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations), checked October 4, 2026. The documented lookback, assumptions, exceptions, and retail-rate estimates should be checked against the version in use.

[^ch06_budgets]: Microsoft Learn, [“Tutorial - Create and manage budgets”](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets), checked October 4, 2026. Budgets notify rather than directly stop consumption; data and evaluation are delayed, purchases are included in actual cost, and action groups can connect notifications to automation at supported scopes.

[^ch06_spending_limit]: Microsoft Learn, [“Azure spending limit”](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit), checked October 4, 2026. Eligible subscription types and the effect of reaching the limit.

[^ch06_other_caps]: AWS, [“Configuring budget actions”](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html), and Google Cloud, [“Manage spend cap budgets”](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) (Preview; updated September 30, 2026), checked October 4, 2026. The providers' controls have different scopes, actions, and timing.

[^ch06_autoscale]: Microsoft Learn, [“Understand autoscale settings in Azure Monitor”](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-understanding-settings), checked October 4, 2026. Metric rules, capacity limits, and cooldown.

[^ch06_quota]: Microsoft Learn, [“Check vCPU quotas”](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas) and [“Resource quota errors”](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/error-resource-quota), checked October 4, 2026. Quota and available capacity are separate checks.

[^ch06_allocation]: Microsoft Learn, [“Troubleshoot allocation failures when you create or resize VMs in Azure”](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/allocation-failure), checked October 4, 2026. Allocation failures and possible remedies.

[^ch06_reservations]: Microsoft Learn, [“On-demand capacity reservation in Azure”](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview), checked October 4, 2026. Creation requires quota and capacity; reserved capacity is billed whether or not it is used.
