# Chapter 4 · Work through a launch with borrowed capacity

Use this guide for a launch that relies on short-term supply and a later acquisition. This example uses constructed demand for a web service and workers borrowed from a batch team.

## Preserve the baseline and the launch cases

The history records the highest one-minute mean offered rate each day. We’ve assumed all those requests were served, with no rejections or growing queue. Check before borrowing a number like that from a dashboard. If a system completes 10,000 requests a second and rejects another 2,000, a completed-work chart leaves 2,000 customers’ requests out of the story.

A surge lasting a few seconds can disappear into a one-minute average. The operators still need to know what happens to response times during the surge.

For the web service, I'd put the historical estimate and the two rollout choices beside each other:

| View | Peak requests/s | What it assumes |
|---|---:|---|
| Historical baseline | 10,000 | Recent pattern continues |
| Staged rollout | 12,000 | Baseline plus 2,000 |
| Full rollout | 14,000 | Baseline plus 4,000 |

The product lead supplies the two increments. Before adding either to the old forecast, ask whether any of the customers in the rollout are already using the service. Here, none are. Volume II, Chapter 16 has a case where some customers have arrived early. Their requests are already in the history, so only the rest go on top.

Leave the 10,000 where we can find it after the launch. I want to be able to check whether the conversation helped the forecast, including the occasions when a perfectly sensible adjustment makes it worse.

Product can choose a staged or full rollout. Either can draw more requests than we estimated. If we need the first stage to hold near 2,000 additional requests per second, find out what Product can do to slow or stop it.

## Check dates and costs

Put day zero on June 28, 2026. Count the temporary machines only after qualification on day 2, June 30. The loan expires at the start of day 32, July 30. The new group is estimated to be ready day 42, August 9. At the staged forecast of 12,000 requests/s there is no room after a failure for those ten days. If July 6 actually peaks at 12,800, the gap becomes 800 requests/s once the loan ends. Agree who can reduce access and who can agree to another loan before returning the machines.

The purchase adds 16 × $40 = $640 a day, or $19,200 per 30 days. Keep the group a year and that’s $640 × 365 = $233,600. Ask Finance which day the clock starts. Azure, for example, bills for a virtual machine’s compute according to its power state.[^ch04_azure_billing] We could be paying for the new group well before it takes its first request.

| Option | After losing one group | Room at staged 12,000 | Room at full 14,000 | Usable | New enterprise cost |
|---|---:|---:|---:|---|---|
| Today: 64 workers, 4 × 16 | 12,000 | 0 | −2,000 | now | none |
| Borrowed: 72 workers, 4 × 18 | 13,500 | 1,500 | −500 | day 2 until day 32 | none; batch work waits |
| New group: 80 workers, 5 × 16 | 16,000 | 4,000 | 2,000 | estimated day 42 | modeled $640 a day |

| Who | Commitment | Needed before |
|---|---|---|
| Product lead | Stage the rollout at the estimated 2,000 additional requests/s, and keep the ability to stop expansion | the rollout |
| Batch owner | Accept a bounded delay with a catch-up plan | the transfer |
| Web operations lead | Qualify the transferred workers, including their behavior when a group fails | the rollout |
| Budget owner | Authorize the $640-a-day purchase within a delegated limit, contingent on supply and the actual terms | the purchase |
| Responsible business executive | Accept the remaining exposure, or change the launch scope or date | the rollout |

## Capture the decision and revisit it

| Question | What the decision record needs |
|---|---|
| What must remain possible? | The service promised and who can change it |
| What have we measured? | Workload, configuration, interval and limits of the test |
| What can we acquire or release? | Resources, readiness dates, failure conditions and dependencies |
| What changes on the bill? | Charges, attribution, payment dates and remaining obligations |
| Who can make it happen? | Who can approve, fund and carry out the change |
| What would reopen the decision? | New demand, a missed date, a failed test or a change in plans |

Give each open question to somebody who can answer it in time. Ask the people whose work we’re putting off what the delay would cost them.

Run the constructed portfolio example from the companion repository root with Python 3.9 or later. It uses the standard library and requires no cloud access.

```sh
python3 examples/capacity_portfolio/run.py
```

Open the [portfolio report](../examples/capacity_portfolio/output/report.md) and find day 32. Compare the baseline and the original staged estimate with the two possible outcomes. Record when the supplier, Product and Batch supplied each date or number. Give every unresolved item an owner and a deadline before the relevant decision expires.

[^ch04_azure_billing]: Microsoft Learn, [“States and billing status of Azure Virtual Machines”](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing), checked October 4, 2026. Compute is billed in the Starting, Running, Stopping, and Stopped (allocated) power states and not once the machine is deallocated, although disks and networking can still incur charges. The page doesn't address how long a constrained configuration takes to obtain or qualify.
