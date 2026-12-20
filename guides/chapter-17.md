# Chapter 17 · Work with the people who know first

Use this guide when a warning could change a purchase, an architecture claim needs review, or a bill reaches the wrong owner.

## Record changes without exposing a confidence

Before requesting a forecast, explain who will receive it and how it will affect funding and decisions. Keep enough detail to test the scenario, including the date you heard about it, the expected date or range, the size of the change and an authorized contact. Share only what the next decision requires. Separate a working estimate, a request for supply, and an allocation you've agreed to hold. Show the customer the translation into demand and the decision you made with it. Measure notice as the interval between the warning and the event. When it shrinks, find out what happened to the last warning.

Weather is early information too, and nobody has to take a risk to share it. Capacity does not run the business, but when severe weather was forecast in the East, the capacity team could pick up the phone, call the operations center, and say, “Move workloads out of East tomorrow. We need to move them to West.” Then came the second conversation, about increasing capacity in West to carry the extra work, because the region taking the load needs room for it before the load arrives. The precaution is not theoretical. On the night of June 29, 2012, a derecho, a fast-moving line of violent thunderstorms, swept through Northern Virginia; the power failure in one Amazon Web Services Availability Zone took Netflix, Instagram, and Pinterest down for hours.[^ch17_derecho] Four months later, as Hurricane Sandy hit New York, Stack Exchange moved its sites from a Manhattan data center running on generator power to its secondary data center in Oregon “as a precaution.” By the next day the facility's operator was preparing to shut off all power, because refueling trucks could not reach the building.[^ch17_sandy]

## Test an interested claim

| Responsibility | Contribution to the decision |
|---|---|
| Domain specialist | Defines the workload and method, produces measurements, explains limitations, and proposes technical changes |
| Capacity and cost team | Tests whether the evidence answers the planning question; joins demand, supply, costs, dependencies, and competing commitments |
| Qualified reviewer | Checks the method and result with enough independence from the preferred outcome to challenge it |
| Business and financial owners | Explain demand and economic assumptions, decide which commitments may change, and accept the remaining exposure |

| Claim | Question that makes it inspectable |
|---|---|
| “Efficiency improved.” | Is the useful outcome unchanged? Were workload mix, latency, quality, durability, maintenance, and recovery conditions comparable? |
| “This is the demand forecast.” | Is it a forecast, sales ambition, funding request, or commitment? Who supplied the assumptions, and are contrary scenarios preserved? |
| “We saved money.” | Was cost removed, deferred, reallocated, or avoided in a hypothetical future? Are migration, parallel running, remaining commitments, and shared costs included? |

For the chapter's example, $10 million drops to $8 million on one budget, a ($10m − $8m) ÷ $10m = 20 percent reduction. Add the $2 million taken on by the platform team and the company still spends $10 million. Record both boundaries, ask whether the platform accepted the work, and send the correction to everyone who saw the first claim.

Ask what a reviewer checked, from arithmetic through reproducing a test or observing production. Retain competing assumptions, measurements, and the dissenting team's account. Give qualified reviewers access to the evidence under the applicable controls. Handle deliberate falsification through the organization’s ethics process.

## Commission a technical investigation

- **Decision:** what the result could change, the money or service at stake, and who can act on it.
- **Question:** the disputed assumption, competing explanations, and the evidence that would distinguish them.
- **Comparison:** baseline period, workload, service and recovery conditions, and cost boundary, agreed before any result exists.
- **People and allowance:** the named specialists, the owning team's part, and the time and money we will spend.
- **Stopping point:** the result, date, or spend that ends the work, including a finding that the existing design is right.
- **Operator:** which team would run a change, and who would maintain anything the investigation builds.

The listening has more mechanics than the joke admits. Before pushing back on a position, I want to restate it well enough that its owner accepts my version. Then it helps to separate what cannot move in the time available, such as a compliance rule, a service-level objective, or capacity already promised, from what can, such as instance family, region, or rollout timing. A position that sounds immovable can often become a testable question: what would need to be true for it to change? And the goal can stay fixed while the tactics move: “hit the budget” leaves far more room than “turn off autoscaling.”[^ch17_listening]

The hypothetical $2 million monthly cost difference implies $24 million per year before transition costs. Bring the actual deployments. Kubernetes nodes can be VMs or physical machines, and placement uses requests, so compare packing and operating effort as well as resource prices.[^ch17_nodes] Test against the same workload and service conditions. Include migration, parallel operation and commitments in the cost boundary. Agree on the final operator before building anything they would have to maintain.

## Correct an allocation

Robust showback, and chargeback where the organization can support it, have been very useful in my experience. Showback makes attributed cost visible to the groups responsible for it; chargeback sends those expenses into official budgets and accounting systems, which the FinOps Framework treats as the primary difference between them. The framework requires showback in any FinOps practice and considers neither more mature; chargeback depends on accounting policy, may not be worth its cost when spending maps to a single cost center or an easily allocated set, and needs a process for corrections after an accounting period closes.[^ch17_showback] I agree with keeping the choice conditional: a mechanism that creates useful responsibility in one organization can create an argument over an unreliable allocation in another.

Shared costs need their own decision. The framework's allocation guidance notes that most organizations fund some shared costs centrally, by an explicit decision it calls an “informed ignore,” and split others by fixed share, proportion, or a proxy metric. It also tracks metadata compliance and the share of cost that cannot be allocated.[^ch17_allocation] A borrowed tag satisfies both measures: it counts as compliant and keeps its cost out of the unallocated total. The first signal may come from the group whose project was borrowed, when it sees a charge for a system it does not run.

Tooling can repeat the mistake faithfully. Azure's tag inheritance, for example, applies subscription and resource-group tags to the usage records of the resources beneath them without changing the resources' own tags.[^ch17_azure_tags] If a new application is running under another team's subscription, inheritance assigns it the wrong owner, and fixing the tag does not by itself repair an earlier month's report. A platform team explaining consumption to its customers should agree the allocation basis with them, put a date on revisiting it, and check that inherited ownership is still correct.

The report has to distinguish direct costs, shared allocations with their basis, and ownership we have not yet resolved. An owner needs a practical way to dispute a line, especially when the report assigns a system the group does not operate. I would move a disputed line into the unresolved total, with a named person investigating it and a date for an answer, rather than leave it on the challenger's bill or drop it from the report. Under chargeback, a correction should move it once the owner is known.

[^ch17_derecho]: Amazon Web Services, [“Summary of the AWS Service Event in the US East Region”](https://aws.amazon.com/message/67457/), July 2, 2012, which describes “a large scale electrical storm which swept through the Northern Virginia area” and a power loss in one Availability Zone; NOAA/NWS Storm Prediction Center, [“The Ohio Valley / Mid-Atlantic Derecho of June 2012”](https://www.spc.noaa.gov/misc/AbtDerechos/casepages/jun292012page.htm), which reports more than two million customers without power; Sean Ludwig, [“Amazon Cloud Outage Takes Down Netflix, Instagram, Pinterest, & More”](https://venturebeat.com/cloud/amazon-outage-netflix-instagram-pinterest/), *VentureBeat*, June 29, 2012. All checked October 4, 2026.

[^ch17_sandy]: Kyle Brandt, [“Failing Over Stack Overflow and Stack Exchange for Sandy”](https://blog.serverfault.com/2012/10/30/failing-over-stack-overflow-and-stack-exchange-for-sandy/), *Server Fault Blog*, October 30, 2012, checked October 4, 2026.

[^ch17_listening]: Tim O'Brien, [“‘Predatory FinOps’: How to Spot It, Stop It, and Keep the Room Together”](https://medium.com/@tobrien/predatory-finops-how-to-spot-it-stop-it-and-keep-the-room-together-6d485698a1bf), September 30, 2025. The listening practices adapt the essay's recommendations, which are proposed practice rather than evidence of results.

[^ch17_nodes]: Kubernetes documentation, [“Nodes”](https://kubernetes.io/docs/concepts/architecture/nodes/) and [“Resource Management for Pods and Containers”](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), accessed October 3, 2026. Nodes may be virtual or physical machines, and the scheduler refuses a placement whose container requests would exceed a node's capacity, even when actual usage on the node is low. Establishes deployment-layer overlap and request-based placement, not a comparative cost advantage.

[^ch17_showback]: FinOps Foundation, FinOps Framework, [“Invoicing & Chargeback”](https://www.finops.org/framework/capabilities/invoicing-chargeback/), accessed October 3, 2026. Identifies formal allocation to accounting budgets as the primary difference between showback and chargeback; says showback is always required and usable at any granularity, neither is more mature, and chargeback depends on accounting policy and may be unwarranted where costs map to a single or easily allocated set of cost centers; includes corrections after period close. The author's experience and proposed practices are separate from the framework.

[^ch17_allocation]: FinOps Foundation, FinOps Framework, [“Allocation”](https://www.finops.org/framework/capabilities/allocation/), accessed October 3, 2026. Notes that most organizations fund some shared costs centrally and split others by fixed, proportional, or proxy-metric methods; describes an explicit decision to budget shared costs centrally as an “informed ignore”; lists metadata compliance and the percentage of cost that cannot be allocated among its KPIs. The borrowed-tag observation is the author's.

[^ch17_azure_tags]: Microsoft Learn, [“Group and allocate costs using tag inheritance”](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/enable-tag-inheritance), accessed October 3, 2026. Supported for EA, MCA, and MPA with Azure plan subscriptions; tags are applied to usage records, not resources. Purchases, and resources that emit no usage at a subscription scope, do not receive inherited subscription tags.
