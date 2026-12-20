# Run the portfolio experiments

Suppose the new workers are two weeks late. How long can the web service keep the workers it borrowed, and what does that mean for the batch team? The companion lets you change the dates in the book's example and see the effect. It runs on Python 3.9 or later with the standard library. All the inputs are in the download, so you can try it without a cloud account.

Clone the [companion repository](../README.md) or download it as a ZIP archive. The [license](../LICENSE) is Apache 2.0. From the directory that contains `examples/`, run the model.

```sh
python3 examples/capacity_portfolio/run.py
```

The report appears in `examples/capacity_portfolio/output/report.md`. The same directory contains a detailed JSON report and CSV files for forecasts, backtests, and decision responsibilities. The [portfolio README](../examples/capacity_portfolio/README.md) describes every input and the limits of the example.

Look under **Cost and attribution**. We owe the workers back on day 32 and expect the new group on day 42. That leaves 42 − 32 = **10 days** to cover.

Now open `examples/capacity_portfolio/fixtures/portfolio.json`. Change `new_supply_ready_days` from 42 to 56 and run the same command again. You should see a gap of 56 − 32 = **24 days**. The proposal near the start of the report hasn’t changed. Would you still make it?

Put the date back. In the same `fixtures` directory, open `events.json`. In revision 1, change `stage` under `gross_increment` from 2,000 to 2,500. Enter the value as `2500` and rerun the report. The June 28 forecast for the staged rollout rises to **12,500 requests per second**.

Restore revision 1 and try the same value in revision 2. The forecast stays at **12,000**. The planners didn’t know about the second revision until July 8. To find out when the planners first had a piece of information, look for `known_at` in `events.json`. In `observations.csv`, compare `date`, when the work ran, with `available_on`, when the planners could first see the measurement.

For the next experiment, restore the events and lower `tested_requests_per_worker_second` from 250 to 220 in `portfolio.json`. With the transfer in place and one failure group down, 54 workers × 220 requests per second gives 11,880. Now we’re 120 short of the staged forecast of 12,000 even while we have the borrowed workers.

The [Chapter 22 guide](chapter-22.md) gives you a decision record to update. For two more variations, open `portfolio.json`. Work in a copy of the fixtures, change one input under `web` at a time, rerun the report, and restore the original value before moving on.

- Set `transfer_per_group` to `[0, 0, 0, 0]`. With one group lost, capacity is 12,000 requests per second against a peak of 12,800. Who can take 800 out of the peak?
- Lower `tested_requests_per_worker_second` from 250 to 230. With the transfer and one group lost, 54 × 230 = 12,420 requests per second. That covers 12,000, but falls short of the observed 12,800. Would you still approve the launch?
- In the late-supply case above, the whole loan runs from day 2 to day 56 and moves 54 × 8 × $40 = $17,280 onto the web budget. Rewrite the recommendation for the batch owner and name who can approve it.

Restore the original fixtures before running the companion's checks. The tests expect the book's original values:

```sh
python3 -m unittest discover \
  -s examples/capacity_portfolio -p 'test_*.py'
```

A passing run ends with `OK`. The checks cover the arithmetic and the assumptions the examples depend on, such as keeping later information out of an earlier forecast and counting an event only once.

Two smaller scripts reproduce the rest of the constructed arithmetic. The first covers Chapter 1's ledger in all five views, Chapter 5's search mix, and the portfolio examples in Volume I, Chapter 5 and Volume II, Chapter 15; the second covers the database arithmetic in Chapter 12:

```sh
python3 examples/portfolio_math.py
python3 examples/data_capacity_math.py
```

The figures in Volume I, Chapter 4 and Volume II, Chapter 14 can be regenerated with:

```sh
python3 examples/capacity_portfolio/figures.py
```

The script replaces both figures' SVG sources in `manuscript/figures`, next to `examples/`, so work in a copy if you want to keep the shipped versions.

The [Chapter 6 guide](chapter-6.md) shows how to collect inventory, monitoring, recommendation and cost data from Azure. The examples were checked against the documentation. To use them for your own plan, run them against your own environment and have the people who operate it help you interpret the results. The same applies to the database and AI benchmark references.

If you extend the [worked portfolio](../examples/capacity_portfolio/README.md), save the first decision along with the measurements and business assumptions behind it. Next time someone moves a date, you'll be able to see what changed, when you could first have known, and what you could still do about it.
