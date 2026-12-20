# Chapter 3 · Record who can change a commitment

Use this guide when several teams need to make a decision together. Name the decision and the last date each option remains open. Record who supplies an assertion, who can check it, who can change the underlying arrangement, and who relies on it. In the constructed launch, full access peaks at 14,000 requests per second against 12,000 after losing a group. A staged launch peaks at 12,000. Borrowing eight workers raises the tested-plan ceiling after failure to 13,500.

## Map the authority

| Condition | Supplied by | Checked by | Can change it | Must also hear |
|------------|-------|-------|-------|-------|
| First stage adds 2,000 requests/s | Product lead | Engineering and operations | Product and the business owner | Operations, Finance |
| Batch work can wait while eight workers move | Batch owner | Batch owner, against a catch-up plan | Batch owner | Product, operations |
| Moved workers ready after two days' testing | Operations | Operations, by testing | Operations | Product |
| Sixteen new workers in about six weeks | Supplier, via Procurement | Operations, at qualification | Supplier and operations | Product, batch owner |
| Money for the new workers | Budget owner | Finance | Budget owner, within a delegated limit | Product, Procurement |
| Service survives loss of one failure group | Business owner | SRE, by testing | Responsible business executive | Everyone relying on it |

Name a primary owner and backup for each decision. Microsoft’s shared-management model discusses how platform and workload responsibilities can meet.[^ch03_azure_caf] Check with your own owners, especially for changes to actual spending and customer obligations.

If a constraint changes, notify everyone on the affected row with the new date or amount. To escalate, annotate the options with the impact, acceptance authority, expiry, and trigger for review. If the batch owner declines, remove the loan. At the original 12,000 ceiling, a full launch then falls short by 14,000 − 12,000 = 2,000 requests/s in the promised failure state. An escalation can change scope or timing. Keep the recorded physical limit until a test supports a new one.

## Give each number a job

| Term | What to put in the record |
|---|---|
| Forecast | Metric, unit, time horizon, input version and date. Keep prior versions. |
| Target | Desired outcome and date. If it happens, estimate the resulting demand. |
| Budget | Approved amount and period, delegated purchase limit and approval route. |
| Request | Work the customer needs served, place and date, allowed substitutions or a narrower launch. Auxon’s inputs show what can go missing when a request arrives as a count of cores in a cluster.[^ch03_sre] |
| Reservation | SKU or service, dates, region, scope, release rule and whether it holds inventory or provides a discount. |
| Commitment | Parties, terms, supply or spend obligation, and consequence if a condition fails. |
| Service-level objective or agreement | Metric, measurement window and what happens if it is missed.[^ch03_sre_slo] |

Check the exact stock-keeping unit (SKU). For Azure's Standard_D4s_v5, D identifies the general-purpose family, 4 is the vCPU count, s indicates premium storage support and v5 identifies the version. The specialized Standard_ND96isr_H200_v5 includes the model of accelerator.[^ch03_sku] Check that a substitute can run the same workload and that switching leaves existing commitments accounted for.

[^ch03_azure_caf]: Microsoft Learn, [“Prepare your organization for the cloud”](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/plan/prepare-organization-for-cloud), Cloud Adoption Framework, checked October 3, 2026. Describes centralized, shared-management, and decentralized operating models and recommends primary and backup owners for each responsibility. Applying the model to capacity decisions is the author's.

[^ch03_sre]: Beyer et al., *Site Reliability Engineering*, [Chapter 18, “Software Engineering in SRE”](https://sre.google/sre-book/software-engineering-in-sre/), quoted from the Auxon case study. Auxon was an internal Google tool; the connection to this chapter's launch is the author's.

[^ch03_sre_slo]: Beyer et al., *Site Reliability Engineering*, [Chapter 4, “Service Level Objectives”](https://sre.google/sre-book/service-level-objectives/), which asks “what happens if the SLOs aren't met?” to tell SLOs from SLAs. Applying the question to the other terms is the author's extension.

[^ch03_sku]: Microsoft Learn, [“Azure virtual machine sizes naming conventions”](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions), checked October 6, 2026. Field order (family, sub-family, vCPUs, additive features, accelerator, version), the additive-feature letters, and the rule that only specialized SKUs launched from the third quarter of 2020 carry the accelerator in the name. The `Standard_D4s_v5` reading follows the page's conventions and examples.
