# Scale Without Surprise — companion guides and examples

Companion guides and code for *Scale Without Surprise: A Practical Guide to Cloud Cost,
Capacity, and Capability* by Timothy O'Brien, first edition, 2026. The current version
is published at https://github.com/withoutsurprise/scale-without-surprise-companion.

## Chapter guides

Use these guides when you want to work through a calculation, inspect an assumption, or try a procedure with the companion examples. The guides use constructed examples. Where a guide points to companion code, you can run it locally and change the sample inputs.

- [Chapter 1 · What Computing Costs](guides/chapter-1.md) reconciles five views of a thirty-day operating ledger and follows a worker loan through attribution, funding, and cash.
- [Chapter 2 · Capacity Is a Decision](guides/chapter-2.md) shows how to calculate degraded headroom and price the hours a supplier holds.
- [Chapter 3 · The Players and the Vocabulary](guides/chapter-3.md) maps launch authority and keeps the forecast, budget, request and reservation distinct.
- [Chapter 4 · The Simplest Practice](guides/chapter-4.md) compares launch scope, funding and readiness dates in the constructed portfolio.
- [Chapter 5 · Knowing Your Workloads](guides/chapter-5.md) shows how to size for the workload mix, test arrivals, and find where work waits.
- [Chapter 6 · Built-In Tools](guides/chapter-6.md) uses a read-only inventory query and reconciles resource, workload and billing evidence.
- [Chapter 7 · AI Services and Token Capacity](guides/chapter-7.md) works through token demand at the busy interval and the limits and commitments that govern model access.
- [Chapter 8 · Measuring AI Workloads](guides/chapter-8.md) calculates model charges per accepted task and tests the model mix against a matched benchmark.
- [Chapter 9 · Orchestration and Agentic Topologies](guides/chapter-9.md) traces the work a single customer request can create across model calls, tools, state, and retries.
- [Chapter 10 · Specialized Hardware](guides/chapter-10.md) works through accelerator memory, serving benchmarks, usable fleet size, and supply terms.
- [Chapter 11 · Exotic Hardware: Quantum and Emerging Capacity](guides/chapter-11.md) prices research access and compares emerging hardware using a watch list and a dated directory.
- [Chapter 12 · Databases and Data-Bound Technologies](guides/chapter-12.md) tests the storage, maintenance, transfer, and recovery assumptions behind a database decision.
- [Chapter 13 · Measuring Value](guides/chapter-13.md) records unit costs and follows a migration from overlap through cash payback.
- [Chapter 14 · Seasonal Variation](guides/chapter-14.md) compares matching-day baselines and tests what Product’s information changed.
- [Chapter 15 · The Long Tail and the Spike](guides/chapter-15.md) ranks projects by resource use and tests the reserve against shared demand changes.
- [Chapter 16 · A Portfolio of Customers](guides/chapter-16.md) shows how to choose whom to plan with directly, keep a dated launch estimate, and reconcile overlapping forecasts.
- [Chapter 17 · The Relationship Discipline](guides/chapter-17.md) shows how to use early warnings, investigate a cost claim, and correct disputed ownership.
- [Chapter 18 · Reserve Capacity](guides/chapter-18.md) compares worker placement, follows the loan calendar, and records the conditions for releasing a reserve.
- [Chapter 19 · Managing Risks and Anomalies](guides/chapter-19.md) turns a failure scenario into a record of shared dependencies, operating constraints, and feasible responses.
- [Chapter 20 · Commitments Between Organizations](guides/chapter-20.md) compares pricing and capacity promises, records internal agreements, and tests purchases against lower demand.
- [Chapter 21 · Multiple Markets](guides/chapter-21.md) traces data across markets, qualifies model deployment and fallback, and records what each local pool can serve.
- [Chapter 22 · The Monthly Capacity Review](guides/chapter-22.md) prepares the review, preserves what was known, and works through the decision to return borrowed workers.
- [Chapter 23 · What Scale Brings](guides/chapter-23.md) tests an annual commitment against movable spending and traces the ledger to its obligations.
- [Chapter 24 · Markets for Compute](guides/chapter-24.md) compares ways to buy or hedge capacity and works through the gap between a financial position and physical supply.

## Run the examples

[Run the portfolio experiments](guides/experiments.md)

From the directory that contains `examples/`, the root of the repository or of
its downloaded archive, run:

```sh
python3 examples/capacity_portfolio/run.py
python3 -m unittest discover -s examples/capacity_portfolio -p 'test_*.py'
python3 examples/portfolio_math.py
python3 examples/data_capacity_math.py
```

Requires Python 3.9+ and the standard library. No credentials, cloud services,
or package installation. Read examples/capacity_portfolio/README.md for the
fixtures, generated outputs, forecast methods, tests, and explicit limits.

All numerical scenarios are constructed. The programs retain assumptions and
expose decisions; they do not authorize actions or establish safe production
configurations.

The two figures the companion generates can be regenerated with:

```sh
python3 examples/capacity_portfolio/figures.py
```

The book and its publishing pipeline are separate. No proprietary records or
production credentials are included.

## License

Copyright 2026 Timothy O'Brien. The code, data, and generated figures in this
repository are licensed under the Apache License, Version 2.0; see `LICENSE`.
That license does not extend to the book, whose text and illustrations are all
rights reserved.
