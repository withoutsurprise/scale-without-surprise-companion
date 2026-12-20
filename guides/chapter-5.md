# Chapter 5 · Test whether a service can carry its workload

Use this guide to check a sizing recommendation or a launch test. Bring the offered work, its mix, the quality target and the resource measurements for the same times. Record who is doing the work, why it runs, what it consists of, and how the mix changes.[^ch05_methods]

## Estimate one plausible limit

Some questions get a useful first answer from very little machinery. Take a hypothetical, deliberately simple workload: stateless, CPU-bound tasks on interchangeable cores, with a tested demand of 0.02 CPU-seconds per task, measured as CPU-seconds consumed divided by tasks completed over the same interval. The utilization law of operational analysis says that utilization, counted here in busy cores, equals throughput multiplied by that demand, $U = XD$.[^ch05_laws] At 1,000 tasks per second, average CPU demand is:

$$
1{,}000\ \text{tasks/second}\times0.02\ \text{CPU-seconds/task}
=20\ \text{cores}.
$$

At a planning utilization of 60 percent, the first estimate is 20 / 0.60 = 33.33, rounded up to 34 cores. Under textbook queueing assumptions, one server that is 60 percent busy makes the average task wait 0.6 / (1 − 0.6) = 1.5 service times; our 34 cores, sharing one queue and about as busy, leave fewer than one task in 300 waiting at all.[^ch05_queueing] A percentage that is cautious for a pool already means real waiting for a single lock, disk, or partition consumer.

Now take the website. We’ve allowed for 12,000 requests per second and can handle 13,500 with the borrowed workers and one group down. Since 13,500 ÷ 12,000 = 1.125, a 12.5 percent increase in work per request would use up our margin.

Suppose a history search takes 22 milliseconds of CPU time and everything else takes 2. Look at what happens if seven requests in a hundred involve a search instead of five.

| Share of requests searching history | Average CPU time per request |
|---|---|
| 5 percent in the test | 0.95 × 2 + 0.05 × 22 = 3.0 ms |
| 7 percent after rollout | 0.93 × 2 + 0.07 × 22 = 3.4 ms |

If CPU still limits us, each worker might handle 250 × 3.0 ÷ 3.4 ≈ 221 requests per second. Across the 54 surviving workers that’s about 11,900. We may miss the response-time target even sooner.

## Inspect waiting before treating low utilization as room

Gregg's USE method—utilization, saturation, and errors—gives resource investigation a disciplined start: for every resource, check all three. He defines utilization as the average time a resource was busy servicing work, saturation as the degree to which it has extra work it can't service, often queued, and errors as the count of error events.[^ch05_use] The averaging matters. Gregg describes a customer whose CPUs were saturated although monitoring, reporting five-minute averages, never showed them above 80 percent; they were hitting 100 percent for seconds at a time. Relating busy, queued, and failing work tells us far more than sorting a spreadsheet of CPU percentages from smallest to largest.

The method extends to software resources and imposed limits: a lock's utilization is the time it was held, its saturation the threads queued for it. In a cloud account, the limit that saturates is often an allowance, such as a container's CPU limit or a disk's provisioned IOPS, which is one way a machine can look idle while its workload is throttled.[^ch05_use_limits]

Put the customer’s work alongside the measurements. If the queue grows while the completion rate stays flat, ask where the work waits. If reported errors fall, check whether more requests are being rejected before they reach the part of the system the chart measures. It helps to have both the application engineer and the platform or database specialist looking at the same interval.

PostgreSQL exposes this kind of saturation directly. Each session in `pg_stat_activity` reports the event it is waiting for, if any: I/O, a heavyweight or lightweight lock, a buffer pin, or the client, among others.[^ch05_waits] Sampled every second or so through a busy period, this query shows where active sessions spend their time:

```sql
SELECT wait_event_type, wait_event, count(*) AS sessions
FROM pg_stat_activity
WHERE backend_type = 'client backend'
  AND state = 'active' AND pid <> pg_backend_pid()
GROUP BY wait_event_type, wait_event
ORDER BY sessions DESC;
```

A null wait type usually means the session is on a CPU or queued in the operating system for one. If most sessions wait on `Lock`, another core will not shorten the wait. We need the transaction holding the lock, which Chapter 12 follows into schema design and application behavior, a long way from the smaller machine the meeting set out to buy.

I use **data-bound workload** for work whose limiting behavior depends materially on data access, movement, layout, state, or coordination. Disk-bound would be too narrow, as a small cache example shows. At 10,000 logical page requests per second and a 99 percent hit rate, assume each miss requires one physical read and hits require none. Physical read demand is:

$$
10{,}000\times(1-0.99)=100\ \text{reads/second}.
$$

Suppose reducing memory moves the hit rate to 95 percent. The new demand is 10,000 × (1 − 0.95) = 500 reads per second: five times as much physical I/O from a four-percentage-point change. If our storage path can sustain 300 reads per second at the required quality, an apparently modest adjustment has crossed the service's limit.

These are constructed numbers; a real investigation has to establish the cache behavior and the storage limit, and PostgreSQL adds a trap. Its `blks_hit` counter includes only hits in its own buffer cache, and its I/O statistics cannot tell a kernel page-cache hit from a read that reached storage. The documentation suggests starting `shared_buffers` at a quarter of a dedicated server's memory and doubts that more than 40 percent helps, because PostgreSQL also relies on the operating system's cache.[^ch05_cache] Shrink the machine, and some of the cache we remove may be one the database's hit ratio never counted.

## Run the arrival pattern you need to support

The workload generator deserves the same skepticism as the system under test. A reassuring latency result means little if the test quietly stopped sending work whenever the service became slow, and many generators do exactly that by default: each simulated client waits for a response before sending its next request.

Gil Tene calls the resulting measurement error coordinated omission: the generator stops sending the requests that would have suffered most.[^ch05_arrivals] In his `wrk2` documentation, a 30-second run aimed at 2,000 requests per second over 100 connections included one 1.4-second server pause. Measured from when each request should have been sent, the 99th percentile was 1.27 seconds; measured from when each was actually sent, 6.04 milliseconds. About 2,800 requests were due during the pause, 7 percent of the 39,500 recorded, but 100 waiting connections could record at most 100 slow responses, too few to reach the 99th percentile.

For a fixed group of employees working through forms, waiting for the previous response before sending another may be a fair simulation. That’s a closed model. Devices reporting on a timer or people arriving from a campaign keep coming when the service slows. That’s an open model. Schroeder, Wierman, and Harchol-Balter found a vast difference in behavior between the two.[^ch05_open_closed] In either case, I want to see what was offered and what the service started, finished, rejected, or left waiting, as well as timeouts and skipped requests. A test can look better simply because some of the work never got sent.

One quick check on a report is to see whether concurrency, throughput and latency agree. In Azure Load Testing, JMeter and Locust use closed models by default. With no pause between requests, Microsoft’s example gives 2,000 users ÷ 0.020 seconds = 100,000 requests per second. A slowdown to 0.200 seconds cuts that to 10,000.[^ch05_azure_testing] That’s Little’s law at work. The average number in the system equals throughput times average time in the system. Include any scripted thinking time in the interval between requests.[^ch05_little]

For the launch I’d use a generator that keeps sending requests at the intended rate. I’d also fail the test on `requests_per_sec` as well as `p95(response_time_ms)` and `percentage(error)`. Otherwise the service can pass by slowing the test down.

I’d keep the latency histograms for the web service along with the offered rate and the number of successful completions. HdrHistogram distributions can be combined to get a p95 across runs. Averaging the displayed p95s won’t give you that result.[^ch05_histogram] If a slide is all you kept, you can’t go back to see what happened during the rough minute.

## Test the scaling assumption

The portfolio's capacity arithmetic multiplies workers by 250, which Chapter 2 justified by treating every configuration as having passed the same test at its full size. Neil Gunther's Universal Scalability Law describes what that leaves out. It gives the relative capacity of $N$ workers, their throughput divided by that of one, as

$$
C(N)=\frac{N}{1+\alpha(N-1)+\beta N(N-1)},
$$

where $\alpha$ measures contention, waiting for something shared, and $\beta$ measures coherency, the cost of keeping copies of shared state consistent.[^ch05_usl] With both at zero, the law is our multiplication. Small coefficients are not small in effect: a contention coefficient of 0.01 gives 54 workers the capacity of 54 / 1.53 ≈ 35, and no number of workers can reach $1/\alpha = 100$ times the throughput of one. Any coherency cost produces a peak at $N=\sqrt{(1-\alpha)/\beta}$, beyond which more workers deliver less; with $\alpha = 0.02$ and $\beta = 0.0002$, it comes at 70 workers.

Gunther asks for at least half a dozen measured load points and warns that the law “is not a crystal ball.” The model cannot predict bad measurements or a failure built into the system, and he describes its application to production data with mixed workloads as a current area of research. If I fit the coefficients for one schema, distribution of data and request mix, I want to see them predict measurements I kept out of the fit. I’d come back to those coefficients when the cache fills, one partition gets hot, or the new customers start asking for much more history.

In our plan, 13,500 assumes the batch machines can become equivalent to the web workers within two days and the rate holds across the configurations we’ll use. Test that rate at the new mix and include the database in the measurement. If throughput starts to flatten, find out what the workers are waiting for before buying more of them.

## Keep the evidence by claim

| Claim | Evidence | What would change it |
|---|---|---|
| 250 requests/second per worker at p95 ≤ 200 ms, errors ≤ 0.1% | Experiment: tested mix, each configuration used | A different mix; a generator that could not hold its rate |
| Next peak of 10,000 requests/second | Measurement and forecast: 16 weeks of daily one-minute peaks of offered requests | Peak demand rejected or queued; sub-minute bursts |
| Staging adds 2,000 requests/second | Business judgment: product lead, dated, staged scope only | Changed scope or customers; the first stage's peak |
| 13,500 requests/second after losing a group | Arithmetic: 54 × 250, linear within tested configurations | A change in the request mix or the limiting resource. Under the CPU estimate above, 12.5% more work per request uses up the staged rollout’s margin. |
| The shared database is not the limit at 13,500 | None yet | A database test at the new mix, before launch |

Leave missing metrics blank and keep the runs that failed. If an application owner spots that we tested a different workload, I want them to be able to point to the line and say where the comparison broke.

[^ch05_methods]: Brendan Gregg, *Performance Analysis Methodology*, https://www.brendangregg.com/methodology.html, accessed October 4, 2026. Gregg notes that the general process predates his 2013 write-up, pointing to Raj Jain, *The Art of Computer Systems Performance Analysis* (1991). Attaching business-change intelligence is this book's emphasis.

[^ch05_laws]: Peter J. Denning and Jeffrey P. Buzen, “The Operational Analysis of Queueing Network Models,” *ACM Computing Surveys* 10, no. 3 (1978): 225–261, https://doi.org/10.1145/356733.356735; Edward D. Lazowska et al., *Quantitative System Performance* (1984), chapter 3, https://homes.cs.washington.edu/~lazowska/qsp/, accessed October 3, 2026. The law holds for measured averages without distributional assumptions; it says nothing about latency.

[^ch05_queueing]: Mor Harchol-Balter, *Performance Modeling and Design of Computer Systems* (Cambridge University Press, 2013), chapters 13–14, https://www.cs.cmu.edu/~harchol/PerformanceModeling/book.html, accessed October 3, 2026. M/M/1 and M/M/k results; the 34-core figure, about 0.29 percent, was computed for this chapter with the Erlang C formula. Real arrivals are often burstier.

[^ch05_use]: Brendan Gregg, *The USE Method*, https://www.brendangregg.com/usemethod.html, accessed October 4, 2026. Gregg also notes a capacity-based definition of utilization; the method sets no universal utilization target.

[^ch05_use_limits]: Gregg, *The USE Method*, https://www.brendangregg.com/usemethod.html, accessed October 4, 2026, sections on software resources (including locks) and cloud computing (hypervisor and container limits). The provider examples are the author's.

[^ch05_waits]: PostgreSQL 18 documentation, “The Cumulative Statistics System,” https://www.postgresql.org/docs/18/monitoring-stats.html, accessed October 4, 2026. The query ran on a disposable PostgreSQL 14 instance, using columns documented for version 18; it has not been run on PostgreSQL 18 or a production database.

[^ch05_cache]: PostgreSQL 18 documentation, “The Cumulative Statistics System” (`blks_hit`, kernel page cache) and “Resource Consumption,” https://www.postgresql.org/docs/18/runtime-config-resource.html (`shared_buffers`), accessed October 4, 2026. The cache arithmetic is a constructed model, not benchmark data.

[^ch05_arrivals]: Gil Tene, “How Not to Measure Latency,” QCon San Francisco 2012, https://qconsf.com/sf2012/dl/qcon-sanfran-2012/slides/GilTene_HowNotToMeasureLatency.pdf, accessed October 3, 2026; `wrk2` README, https://github.com/giltene/wrk2, accessed October 4, 2026. The percentiles and the 39,500 requests recorded after a 10-second calibration period are from the README's second example; the other request counts are this chapter's arithmetic. `wrk2` is an HTTP tool.

[^ch05_open_closed]: Bianca Schroeder, Adam Wierman, and Mor Harchol-Balter, “Open Versus Closed: A Cautionary Tale,” NSDI 2006, https://www.usenix.org/conference/nsdi-06/open-versus-closed-cautionary-tale, accessed October 4, 2026. The workload examples are the author's.

[^ch05_azure_testing]: Microsoft Learn, [“What is Azure Load Testing?”](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/overview-what-is-azure-load-testing), [“Configure Azure Load Testing for high-scale load”](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/how-to-high-scale-load), and [“Load test configuration YAML”](https://learn.microsoft.com/en-us/azure/app-testing/load-testing/reference-test-config-yaml), checked October 4, 2026: supported tools, the RPS formula and 2,000-user example, and fail criteria. JMeter's [Open Model Thread Group](https://jmeter.apache.org/usermanual/component_reference.html) is marked experimental; [Locust's wait time](https://docs.locust.io/en/stable/writing-a-locustfile.html) “can only constrain the throughput.” The 200-millisecond case is this chapter's arithmetic. No Azure load test was run for this book.

[^ch05_little]: John D. C. Little, “A Proof for the Queuing Formula: $L = \lambda W$,” *Operations Research* 9, no. 3 (1961): 383–387, https://doi.org/10.1287/opre.9.3.383. *Quantitative System Performance*, chapter 3, adds think time and recommends the law for checking the consistency of measurements. It relates averages, not percentiles.

[^ch05_histogram]: HdrHistogram README, https://github.com/HdrHistogram/HdrHistogram, accessed October 4, 2026. Histograms are additive and can correct for coordinated omission when the intended interval is known; neither shows the workload was representative.

[^ch05_usl]: Neil J. Gunther, “Universal Scalability Law,” https://www.perfdynamics.com/Manifesto/USLscalability.html, accessed October 4, 2026. Formula, ceiling, peak, and the cautions quoted; first published in 1993 as the “super serial” model. The numerical examples and limits on extrapolation are the author's.
