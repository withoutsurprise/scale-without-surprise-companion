# Chapter 14 · Recreate and score a dated forecast

Use this guide to reconstruct what could have been forecast on a decision date and what changed later. The worked portfolio uses sixteen weeks of constructed daily peaks. Run the example from the companion repository root with Python 3.9 or later. It uses the standard library.

```sh
python3 examples/capacity_portfolio/run.py
```

Open the [generated portfolio report](../examples/capacity_portfolio/output/report.md). Keep the CSV output and inputs to reproduce the comparison.

## Define the series and freeze each date

Ten thousand users can each make one request, or they can open an AI feature that calls half a dozen services while they wait. You can be exactly right about customer growth and quite wrong about the machines you'll need. For our web service I want to forecast the busiest minute of each day. We measure all the requests offered to the service in that minute, including the ones we couldn't serve.

A minute with 600,000 requests gives us 600,000 / 60 = 10,000 requests per second. If that's our busiest minute, the daily peak is 10,000. A shorter burst can be higher. Now try to find it on a chart of the whole month. Azure Monitor's metrics explorer can pick a coarser time grain as you widen the view, smoothing away the very peak you're looking for. Keep the resource scope, metric, aggregation and time grain with the result. For complete one-minute request totals, Sum adds the requests and Count tells you how many measurements you collected. Even an interval with no measurement may come back as NULL or zero, depending on the metric.[^ch14_azure_metrics]

I'd be especially suspicious of a drop during a migration. Did demand disappear or did we stop counting it when it moved? Before filling a blank with zero or carrying yesterday's value forward, find out what the collector was following. Keep the measured values distinguishable from the ones you supplied. The companion takes the simplest way out and stops if a required weekday is missing.

Keep both the date an observation describes and the date it became available. The fixture uses the fields date and available_on. This is a minimal application of bitemporal history.[^ch14_bitemporal] Create separate dated records for changes to launch scope or expected arrivals.

## Calculate and compare usable baselines

Use the most recent available observation from the matching weekday.[^ch14_simple] For an unbroken daily series with weekly period seven, use $\hat y_{T+h\mid T}=y_{T+h-7(k+1)}$, where $T$ is the origin, $h$ is the horizon in days and $k=\lfloor(h-1)/7\rfloor$. For a June 28 origin and July 6 target the horizon is eight days, so $k=1$. The latest observed matching day is June 22 and its peak, 10,000 requests per second, is the forecast. Exclude June 29 because it is beyond the origin.

Compare with the mean of the four most recent available matching days. The last four Mondays in the fixture are 9,860, 9,910, 9,940 and 10,000, giving (9,860 + 9,910 + 9,940 + 10,000) ÷ 4 = 9,927.5. The mean is lower for this growing series. Check whether that lower value holds up across origins.

Roll the forecast date forward and use only observations and business information available at each origin.[^ch14_rolling] The fixture begins at four weeks of history and advances in weekly steps. Compare one, seven, eight, fourteen and forty-two days. Count the completed test cases, flag overlapping periods and retain later untouched observations for checking a model selected using this history.

## Read error in the unit of the decision

Forecast error is actual demand minus forecast demand.

$$
e_{T+h}=y_{T+h}-\hat y_{T+h\mid T}.
$$

A positive error means we underestimated. Mean absolute error (MAE) gives the average size of our misses. Root mean squared error (RMSE) averages the squared errors and takes the square root, giving large misses more weight. Both are in requests per second here. Minimizing MAE leads to a forecast of the median, while minimizing RMSE leads to one of the mean. To compare services of very different sizes, I can use Hyndman and Koehler's mean absolute scaled error (MASE). Divide each absolute forecast error by the seasonal-naive benchmark's mean absolute error on that service's training data, then average the ratios.[^ch14_accuracy]

Percentage errors are the familiar alternative and, for capacity, the riskiest. They're undefined at zero demand and unstable near it, and the mean absolute percentage error, or MAPE, leans one way: an underforecast can't miss by more than 100 percent of what happened, while an overforecast can miss by any amount. Gneiting showed that the forecast that scores best on MAPE “tends to support severe underforecasts, as compared to the mean or median.”[^ch14_mape] A capacity team scored on MAPE is being nudged toward running short.

For the companion's fixed methods, selected rolling results are:

| Horizon | Cases | Seasonal-naive MAE (bias) | Four-week mean MAE (bias) |
|---|---:|---:|---:|
| 1 day | 12 | 63.33 (45.00) | 116.25 (116.25) |
| 8 days | 11 | 94.55 (89.09) | 160.68 (160.68) |
| 42 days | 7 | 298.57 (298.57) | 367.50 (367.50) |

All errors are in requests per second. The companion's CSV also shows seven and fourteen days. Those rows repeat the one- and eight-day results because the example shifts a fixed weekday pattern each week.

Bias, the mean signed error, appears in parentheses because it belongs beside the size of the misses. Errors of plus 1,000 and minus 1,000 average to zero, although neither planning period was right. Where bias equals MAE, as it does for both methods at forty-two days and for the four-week mean throughout, every miss was an underforecast. That's the signature of a method that can't see the growth: change the model, find the source of the growth, or hold more room, but don't wait for the misses to cancel.

Purchasing makes the misses asymmetric. Buying too early can create an avoidable obligation; buying too late can leave us without supply at any acceptable price. When the decision needs a high quantile, say a level next Monday's peak should stay below 95 times in 100, the matching score is the quantile score, or pinball loss, which weights a shortfall by $p$ and an excess by $1-p$.[^ch14_quantile] At $p=0.95$, a request per second of shortfall counts 0.95 / 0.05 = 19 times as much as one of idle supply. Choosing the quantile is a statement about what running short costs, and it belongs to the people who carry that cost, not to whoever configures the forecast.

We should be equally careful about how often we revisit the comparison. If we keep choosing whichever model performs best on the same history, that history has become part of the fitting, and a strong claim about the winner needs later, untouched periods.

## Check whether adjustments helped

Hyndman and Athanasopoulos recommend adjusting a forecast sparingly, when you have information the model lacks, and documenting why. In their tourism case study a committee's forecasts stayed so optimistic that they ask whether somebody had confused forecasts with targets.[^ch14_judgment] In more than 60,000 supply-chain forecasts, Fildes and colleagues found that larger adjustments tended to help and small ones often hurt. Upward adjustments were much less likely to help than downward ones.[^ch14_fildes]

| Outcome | Actual | Baseline error | Adjusted error | Change in absolute error | Margin after transfer |
|---|---:|---:|---:|---:|---:|
| Staged launch proceeds | 12,800 | +2,800 | +800 | −2,000 | 700 |
| Launch delayed | 10,200 | +200 | −1,800 | +1,600 | 3,300 |

Each error is the actual minus 10,000 or 12,000, and the margin is the 13,500 requests per second that the transfer configuration serves after losing a failure group, minus the actual. In the first outcome, the adjustment helped and still left only 700 of degraded headroom; in the second, the condition behind it didn't occur on schedule. These are alternative constructed histories, so averaging them would tell us nothing about a real success rate.

Leave the July 8 revision out when scoring the June 28 estimate for July 6. If it slips in, the staged case produces 10,000 + 2,800 = 12,800, an artificial zero error. Score original and adjusted forecasts with the same realized series. Compare by adjustment direction and size across events.[^ch14_fva] Preserve the forecast date and assumptions on any separate spending projection. Azure Cost Analysis used a regression over at most 90 days of historical usage in the cited documentation.[^ch14_azure_forecast]

## Check intervals and the ordering horizon

A **prediction interval** gives a range with a stated probability under a model and its assumptions. We can check whether a claimed 90 percent interval contains roughly 90 percent of later outcomes at the horizon we care about. A low-demand and a high-demand business scenario give us a different kind of range.[^ch14_intervals] Both can help a decision, but our staged 12,000 and full-rollout 14,000 cases don't become the 50th and 95th percentiles merely because those labels would make the chart easier to present. We haven't established those probabilities.

Checking coverage needs more evidence than it sounds. Coverage is easy to satisfy with an interval too wide to be useful, so width has to be judged alongside it, and sample size is the harder problem. With seven forty-two-day cases, an interval claimed at 90 percent that actually covered 70 percent would still contain six or seven outcomes about a third of the time, $7(0.7)^6(0.3)+0.7^7\approx0.33$, and overlapping cases carry less information than independent ones. Until the history is long enough, a stated probability at the purchasing horizon is an assumption, not a measurement.

Keep coverage and interval width by decision horizon. Business scenarios for scope changes can be useful on the same page when their probabilities have yet to be established. Look at current lead times and minimum bookings when deciding how far ahead to test. In October 2026, AWS’s future-dated capacity reservations took requests 5 to 120 days ahead, recommended eight weeks of notice, and held most to a fourteen-day minimum.[^ch14_dated_supply] AWS’s old Scheduled Reserved Instances were unavailable.[^ch14_scheduled_ri]

[^ch14_azure_metrics]: Microsoft Learn, [“Azure Monitor metrics aggregation and display explained”](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/metrics-aggregation-explained), accessed October 3, 2026. Documents automatic time-grain selection, smoothing at coarser grains, the Sum and Count aggregations, and NULL versus zero, which each resource provider chooses for its platform metrics. The request-rate calculation is a constructed example, not a claim that every Azure service exposes that metric.

[^ch14_bitemporal]: Martin Fowler, [“Bitemporal History”](https://martinfowler.com/articles/bitemporal-history.html), April 7, 2021, accessed October 3, 2026. Distinguishes actual history from record history, also known as valid time and transaction time. Applying the idea to forecast evaluation is the author's analysis.

[^ch14_simple]: Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice*, third edition, section 5.2, “Some simple forecasting methods,” https://otexts.com/fpp3/simple-methods.html, accessed October 3, 2026. Defines the seasonal-naive method, including its general form for horizons beyond one season, and says a new method that does not beat these benchmarks is not worth considering. The four-week matching-weekday mean and numerical fixture are constructed for this book.

[^ch14_rolling]: Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, section 5.10, “Time series cross-validation,” https://otexts.com/fpp3/tscv.html, accessed October 3, 2026. Describes evaluation on a rolling forecasting origin, including multi-step horizons. The companion's weekly origins and evidence-availability dates are this book's adaptation.

[^ch14_accuracy]: Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, section 5.8, “Evaluating point forecast accuracy,” https://otexts.com/fpp3/accuracy.html, checked October 4, 2026. Defines forecast errors, MAE, RMSE, and the seasonal form of MASE, which it attributes to Hyndman and Koehler (2006); notes that minimizing MAE leads to forecasts of the median and minimizing RMSE to forecasts of the mean; and describes the limitations of percentage errors. The consequences for this portfolio are the author's analysis.

[^ch14_mape]: Tilmann Gneiting, “Making and Evaluating Point Forecasts,” *Journal of the American Statistical Association* 106, no. 494 (2011): 746–762, https://doi.org/10.1198/jasa.2011.r10138; preprint https://arxiv.org/abs/0912.0902, checked October 4, 2026. Shows that the absolute percentage error is consistent for a non-standard functional, the median of order −1, rather than for the mean or median; the quoted phrase is from the preprint. The consequence for how capacity teams are scored is the author's inference.

[^ch14_quantile]: Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, section 5.9, “Evaluating distributional forecast accuracy,” https://otexts.com/fpp3/distaccuracy.html, accessed October 3, 2026. Defines the quantile score, or pinball loss, which penalizes an observation above the forecast quantile in proportion to $p$ and one below it in proportion to $1-p$. Reading the 19-to-1 ratio as a cost ratio is the author's interpretation and assumes costs that grow linearly with the miss.

[^ch14_judgment]: Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, section 6.7, “Judgmental adjustments,” https://otexts.com/fpp3/judgmental-adjustments.html, checked October 4, 2026. Recommends adjusting sparingly, for important information the model lacks and not to correct a pattern it is thought to have missed; reports that small adjustments, especially upward ones, hinder accuracy; recommends documenting and justifying adjustments; and presents the Tourism Forecasting Committee example. It does not establish that every relationship-derived adjustment improves a forecast.

[^ch14_fildes]: Robert Fildes, Paul Goodwin, Michael Lawrence, and Konstantinos Nikolopoulos, “Effective Forecasting and Judgmental Adjustments: An Empirical Evaluation and Strategies for Improvement in Supply-Chain Planning,” *International Journal of Forecasting* 25, no. 1 (2009): 3–23, https://doi.org/10.1016/j.ijforecast.2008.11.010, accessed October 3, 2026. More than 60,000 forecasts from three manufacturers and a retailer; adjustments improved average accuracy in three of the four companies, and upward adjustments were more often in the wrong direction, consistent with optimism. The data describe product demand, not computing workloads.

[^ch14_fva]: Michael Gilliland, “FVA: A Reality Check on Forecasting Practices,” *Foresight: The International Journal of Applied Forecasting*, no. 29 (Spring 2013): 14–18, https://forecasters.org/wp-content/uploads/FVA_A-Reality-Check_Foresight29.pdf, accessed October 3, 2026. Defines forecast value added as the change in a forecasting performance metric attributable to a particular step or participant in the process, starting from a naive forecast. Applying it to capacity adjustments is the author's suggestion.

[^ch14_azure_forecast]: Microsoft Learn, [“Quickstart: Start using Cost Analysis,” section “Forecasting costs in Cost Analysis”](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis#forecasting-costs-in-cost-analysis), checked October 4, 2026. The forecast uses historical usage and a time-series linear regression model, changes with the period and filters selected, and looks back 28 days for forecasts up to 28 days, the forecast's own length up to 90 days, and 90 days beyond that. That it cannot learn an annual peak is the author's inference from the lookback.

[^ch14_intervals]: Hyndman and Athanasopoulos, *Forecasting: Principles and Practice*, section 5.5, “Distributional forecasts and prediction intervals,” https://otexts.com/fpp3/prediction-intervals.html, accessed October 3, 2026. Supports the distinction between point forecasts, forecast distributions, and prediction intervals; this book's rollout scenarios are not calibrated intervals.

[^ch14_dated_supply]: Amazon Web Services, [“Concepts for Amazon EC2 Capacity Reservations”](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/cr-concepts.html), checked October 4, 2026. Future-dated requests 5 to 120 days ahead, at least 56 days recommended, assessed partly against forecast supply and possibly unsupported; minimum commitment 14 days for most instance types and 12 weeks for U and X; minimum 32 vCPUs. Eligible instance types and terms change over time.

[^ch14_scheduled_ri]: Jeff Barr, [“New – Scheduled Reserved Instances”](https://aws.amazon.com/blogs/aws/new-scheduled-reserved-instances/), AWS News Blog, January 13, 2016, with an update dated September 3, 2024, accessed October 3, 2026. The original offer covered recurring daily, weekly, or monthly windows on a one-year term; the update says they can no longer be purchased and that AWS has no capacity available or plans to make it available.
