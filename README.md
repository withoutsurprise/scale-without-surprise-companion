# Scale Without Surprise — companion guides and examples

Companion guides and code for *Scale Without Surprise: A Practical Guide to Cloud Cost,
Capacity, and Capability* by Timothy O'Brien, first edition, 2026. The current version
is published at https://github.com/withoutsurprise/scale-without-surprise-companion.

## Chapter guides

Use these guides when you want to work through a calculation, inspect an assumption, or try a procedure with the companion examples. The guides use constructed examples. Where a guide points to companion code, you can run it locally and change the sample inputs.

- [Chapter 1 · What Computing Costs](guides/chapter-1.md) reconciles five views of a thirty-day operating ledger and follows a worker loan through attribution, funding, and cash.
- [Chapter 7 · AI Services and Token Capacity](guides/chapter-7.md) works through token demand at the busy interval and the limits and commitments that govern model access.
- [Chapter 9 · Orchestration and Agentic Topologies](guides/chapter-9.md) traces the work a single customer request can create across model calls, tools, state, and retries.
- [Chapter 16 · A Portfolio of Customers](guides/chapter-16.md) shows how to choose whom to plan with directly, keep a dated launch estimate, and reconcile overlapping forecasts.
- [Chapter 19 · Managing Risks and Anomalies](guides/chapter-19.md) turns a failure scenario into a record of shared dependencies, operating constraints, and feasible responses.
- [Chapter 24 · Markets for Compute](guides/chapter-24.md) compares ways to buy or hedge capacity and works through the gap between a financial position and physical supply.

## Run the examples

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
