# Chapter 1 · Reconcile an operating ledger

Use this guide when an expected saving appears on one team’s report and you need to find out whether the company will pay less. Bring a dated billing export, the applicable commitments, and a person who can explain the work behind the largest lines. The example uses a constructed thirty-day operating ledger for one regional business. It includes effective cloud rates and assigned facility and equipment costs. Payroll and the European operation are outside its boundary.

## Put all five views on the same basis

From the repository root, run the following with Python 3.9 or later. The script uses the standard library and prints JSON without cloud access.

```sh
python3 examples/portfolio_math.py
```

Open the `ledger` result and its `views` in the output. The [example source](../examples/portfolio_math.py) defines the cost rows and assignment by team. Each view totals $448,000. Each work row’s location and charge splits must also agree before the views are returned.

| View | Question | Reconciled result |
|---|---|---|
| Work | What activity does this money support? | Data $120,000, assistant $100,000, web $76,800, shared platform $60,000, shared network, observation and support $39,600, legacy $24,000, replacement $18,000, batch $9,600 |
| Team attribution | Whose cost record carries it? | Data $120,000, assistant $80,000, web $76,800, legacy $24,000, network $21,600, replacement $18,000, observation $18,000, retrieval $12,000, batch $9,600, evaluation and platform $8,000, other consumers $60,000 |
| Location | Which site or provider has the work? | Provider A $142,800, Provider B $208,000, private data center $97,200 |
| Charge behavior | How much can change with usage in the period? | Fixed or committed floor $281,500, usage-sensitive amount $166,500 |
| Funding | Which budget covers the work? | Website $76,800, Support $100,000, central engineering and IT $219,600, modernization $42,000, operations and finance reporting $9,600 |

In your ledger, record the period, currency, run-rate basis, data source, and inclusion rules before grouping. Assign a stable work identifier and retain the underlying amounts. Preserve a visible unresolved amount when attribution is uncertain. For a shared charge, record why you chose the driver and who can correct it. An assistant that costs $100,000 can have only $80,000 on its own team’s report because retrieval and evaluation carry $12,000 and $8,000. Use the work view for workload concentration and the team view to find the people who can explain the numbers.

Record actual days alongside a normalized total. If this entire ledger accrued daily at $448,000 ÷ 30, a twenty-eight-day period would cost about $418,133 and a thirty-one-day period about $462,933. Raw monthly totals would show a $44,800 increase with the same daily rate. Track seasonality alongside the floor and variable amount, since a monthly demand peak can move consumption without changing the contract.

## Trace the effect of a proposed change

| Question | Loan of eight already-paid workers for thirty days | Purchase of sixteen additional workers |
|---|---|---|
| How much and when? | 8 × $40 × 30 = $9,600 in attributed cost | 16 × $40 = $640 a day, or $19,200 over thirty days at the assumed rate |
| Whose records move? | Web goes from $76,800 to $86,400. Batch goes from $9,600 to zero for workers during the loan. Funding moves with approval from the budget owners. | Web carries the new resource cost. The website product line needs spending authority before it places an order. |
| What payment changes? | Moving the existing workers adds $0 to enterprise payments from the transfer itself. | Compare the effective date and terms with existing coverage. Under the example’s assumptions the thirty-day operating total rises to $467,200. |
| What still takes work? | Qualify the workers, agree what batch can defer, and estimate when it can finish the delayed work. | Qualify the delivered supply and verify it can serve before promising the extra capacity. |

For each alternative, record what you pay today, what ends or begins by date, and the evidence for each change. Check whether a lower level of usage would leave a commitment unfilled, reduce the rate discount on the remaining work, or simply release capacity for another tenant. Identify one-time charges, duplicate running costs during a change, and labor in the same comparison. Leave an unknown effect open and identify who can estimate it.

## Inspect the billing evidence

The FinOps Foundation’s FOCUS cost and usage data distinguishes list, contracted, billed, and effective cost. Version 1.4 also adds invoice detail and expands contract commitment data.[^ch01_focus] Verify the version your provider actually exports. Keep the contractual rate and payment schedule visible even if you import the billing lines. A negotiated effective rate helps reconcile a cost report. It takes the contract and the remaining usage to estimate what the next payment will be.

In this example the output includes the transfer under `batch_transfer_30_days`. If your launch decision depends on whether the loan is still in force at a particular peak, continue with the [portfolio report](../examples/capacity_portfolio/output/report.md) and its ready and return dates. For a production decision, replace the dates, rates, and service assumptions with your own evidence.

[^ch01_focus]: FinOps Foundation, [FOCUS Specification 1.4](https://focus.finops.org/docs/specification/v1-4/), ratified June 4, 2026; Shawn Alpay and Matt Cowsert, [“Introducing FOCUS 1.4: Invoice Reconciliation, Commitment Details, and Specification Maturity”](https://www.finops.org/insights/introducing-focus-1-4/), FinOps Foundation, June 10, 2026; both checked October 3, 2026. The Cost and Usage dataset carries List Cost, Contracted Cost, Billed Cost, and Effective Cost; version 1.4 adds Invoice Detail and Billing Period datasets and expands the Contract Commitment dataset, introduced in 1.3, from 13 to 30 columns. When checked, the FOCUS home page listed the AWS, Microsoft Azure, and Google Cloud exports at version 1.2. The allocation and decision practices described here are the author's recommendations, not claims that the specification resolves business ownership.
