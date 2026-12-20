# Chapter 19 · Test a recovery assumption

Use this guide with the owners of a service that already has a recovery plan. Choose one failure the organization believes the plan covers. Leave the review with a dated decision about what the destination can carry, who can authorize the move, and which gaps need evidence or funding.

## Choose the event and the commitment

Mark the boundary before counting what survives. Include the main system, its standbys, and the services and people needed to recover. These are starting points for a dependency review.

| Boundary | What to verify |
|---|---|
| Host or accelerator | Whether another qualified unit can take the offered workload, including work already in flight |
| Rack | Whether replicas share power shelves, switches, interconnect, or another rack-level dependency |
| Facility | Whether another building can take live traffic and recovery work with the original building and its access routes unavailable |
| Region | Whether the destination shares a grid, carrier route, operators, supplier, or control service with the affected region |
| Several regions or suppliers | Whether customers and competing buyers need the same alternatives while the event disrupts the suppliers that were supposed to provide them |

Write down how the event changes demand, deliverable supply, eligible locations, or cost. Extreme weather, an energy restriction, conflict, an earthquake, a change in regulation, and a change in customer behavior can all affect that list in different ways. A security rebuild may need both the old and clean environments at once. A surge may require more capacity with every machine healthy. Ask which assumption would have to change for the existing plan to become infeasible.

Hurricane-season outlooks inform a scenario and its review date. NOAA's August 2026 Atlantic outlook put the chance of a below-normal season at 75 percent and explicitly excluded a forecast of individual landfalls.[^ch19_atlantic] Texas's 2021 freeze is a reminder to verify backup power, fuel supply, and contractual exposure separately. Wholesale electricity reached the then-applicable $9,000/MWh emergency cap, and some households on wholesale-indexed plans faced extraordinary bills.[^ch19_cap][^ch19_griddy] Find the clause that determines whether any of a provider's emergency costs are payable by your organization.

Two regions can also have a common exposure that reaches past the data centers. In March 2026 Amazon reported disruption to the AWS Bahrain region during armed conflict and asked customers in the affected regions to continue migrating elsewhere.[^ch19_meconflict] For this scenario, ask the provider what dependencies it can disclose and which destinations can accept the service and its data. Involve the legal and operating owners before treating a destination as eligible. If you cannot establish independence, carry that gap into the review.

## Write one scenario record

Copy these fields into the record for the service.

| Field | What to enter |
|---|---|
| Event and evidence | Failure boundary, date, credible warning, and evidence that would change the assumed scope |
| Work and deadline | Workloads, peak offered demand in a service unit, minimum usable service, allowable delay or data loss, and recovery deadline agreed with the business owner |
| Shared dependencies | Power, network, data and backups, identities and credentials, control services, staffing, access, and suppliers the primary and destination rely on |
| Surviving capacity | Tested rates at each destination, test dates, workload mix, quality limits, current ordinary traffic, and recovery throughput |
| Destination eligibility | Data and jurisdiction restrictions, quotas, replica or restore state, storage, routing, and minimum operating staff |
| Supply and commitments | Quantity held, activation time, provider promise during a shortage, and time to order, receive and qualify anything still missing |
| Decision and trigger | Who declares the event, who can move traffic or defer work, the trigger for each action, and when the decision is revisited |
| Accepted gaps | Open gap, owner with authority to accept it, consequence, next evidence or action, and review date |

Timing starts at detection and includes authorization, availability, restore or replication catch-up, qualification, and traffic movement. Use the critical path and account for activities the team can do in parallel. If those steps take longer than the service commitment allows, work out which one can happen in advance. For geomagnetic storms, NOAA Watches may leave time to call providers and check the supply plan. Warnings usually leave minutes to a couple of hours. Alerts indicate a threshold has already been reached.[^ch19_swpc] Follow the operating procedures and people responsible for the event when deciding whether to move traffic.

Check provider behavior for the actual product. Microsoft distinguishes choosing Azure regions from configuring replication and initiating failover. A region pair alone provides no automatic recovery, and Microsoft-managed failover for geo-redundant storage is described as a last resort after repeated failed recovery attempts.[^ch19_azure_pairs] Record which team can start recovery and what service it has demonstrated with its own configuration.

## Calculate capacity at each destination

Work in qualified service units, such as requests per second at the agreed latency, error rate and request mix. For each surviving destination, add its ordinary traffic, the traffic routing sends it from failed locations, and any concurrent recovery work competing for the same resources. Compare that total with the destination's qualified rate under the degraded configuration and with the operating ceiling. Record the shortfall at each destination even if the aggregate looks sufficient.

For an initial check, assume $N$ equal, independent regions each sustain qualified rate $C$, traffic stays evenly split, one region is lost, and recovery work adds no demand. If a survivor can carry up to $u_{\mathrm{max}}$ of $C$, each region's normal utilization $u$ must satisfy

$$
u \le \frac{N-1}{N}u_{\mathrm{max}}.
$$

With two regions and a survivor ceiling of 80 percent, either region needs to carry the whole $2uC$ after loss. Normal utilization reaches its ceiling at 40 percent because $2 \times 0.4C = 0.8C$. With three equal regions, that ceiling becomes about 53.3 percent because $3 \times 0.533C / 2 \approx 0.8C$. These are bounds for the scenario. Recalculate with actual routing, dependencies, state, and restoration work before adopting a design.

To compare designs at the same hypothetical rate of $0.8C$ with a survivor ceiling of 80 percent, two regions need $C$ each, for $2C$ total. With three regions, the two survivors each need to carry $0.4C$, so each region must buy $0.4C/0.8 = 0.5C$, or $1.5C$ total across three. The apparent 25 percent compute saving ($0.5C/2C$) comes with a third operating location and, for a design that keeps a copy in each region, another copy of state and more replication. Price both arrangements against the same service promise.

For the companion's synthetic example of how placement changes the number of surviving workers, see [the capacity portfolio](../examples/capacity_portfolio/README.md). Its modeled failure is a worker-group loss. A regional recovery needs its own routing, state and dependency evidence.

## Decide what to test and when to review

Start with a tabletop to find inaccessible credentials, missing decision authority, and delivery assumptions. Have the service operators choose a controlled failover or load exercise to measure throughput with the real request mix and restoration load. Keep the missing evidence visible if the team cannot safely perform a test. For a multi-provider fallback, check model quality, data handling, quotas and common infrastructure as well as the change to routing.

Review regional headroom and provider commitments with the monthly capacity review. A starting cadence for a broader supply-chain or pandemic tabletop is every six months. Reopen the record whenever a move, staffing change, demand shift, or new rule invalidates the old assumptions. Bring one decision to each review, such as buying reserve by a certain date, changing routing, negotiating which work can wait, or asking the business owner to accept a gap through the next review.

[^ch19_atlantic]: NOAA Climate Prediction Center, [2026 Atlantic Hurricane Season Outlook](https://cpc.ncep.noaa.gov/products/outlooks/hurricane.shtml), August 2026 update, checked October 4, 2026: a 75 percent chance of a below-normal season amid a strong El Niño; "not a seasonal hurricane landfall forecast"; "it only takes one hurricane (or tropical storm) to cause a disaster."

[^ch19_cap]: ERCOT, [Market notice M-C021521-01](https://www.ercot.com/services/comm/mkt_notices/archives/5196), February 15, 2021. Implements the PUCT order to reflect firm load shed in scarcity pricing and keep the $9,000/MWh cap in effect. Historical event, not a current price-cap claim.

[^ch19_griddy]: Texas Attorney General, [Forgiveness of $29 million in electric bills after suing Griddy Energy](https://www.texasattorneygeneral.gov/news/releases/ag-paxton-ensures-forgiveness-29-million-electric-bills-24000-texans-after-suing-griddy-energy-llc), March 16, 2021. About 24,000 former customers released from $29.1 million in unpaid bills. A retail-consumer case, not evidence of cloud pass-through.

[^ch19_meconflict]: Amazon, [AWS Bahrain Region disrupted by ongoing conflict](https://www.aboutamazon.com/news/aws-bahrain-region-middle-east-conflict), March 24, 2026. Asks customers with workloads in the affected regions to continue migrating; gives no recovery timeline.

[^ch19_swpc]: NOAA/NWS Space Weather Prediction Center, [“Subscription Services”](https://www.spaceweather.gov/content/subscription-services), checked October 4, 2026: Watches cover up to 72 hours with lower confidence in intensity and timing; Warnings, from upstream solar-wind data, come "minutes to a couple of hours in advance"; Alerts mark a threshold reached.

[^ch19_azure_pairs]: Microsoft Learn, [Azure region pairs and nonpaired regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired), checked October 3, 2026: pairing does not "provide automatic high availability, disaster recovery capabilities, or failover"; customers should not rely on Microsoft-managed failover as their primary recovery approach, which for GRS storage "is only performed in catastrophic situations and after repeated failed recovery attempts."
