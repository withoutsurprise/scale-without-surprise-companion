# Chapter 15 · Ranking projects and protecting shared headroom

Work with one resource pool, location, time resolution, and service target at a time. The scenarios are constructed.

## Rank within a shared constraint

Rank projects by use within the pool’s busy interval. Accumulate usage down the list and calculate each subtotal’s share of the pool. Keep a separate ranking by expenditure. In this example 20 projects account for 800 ÷ 1,000 = 80 percent of busy-interval demand. The other 1,000 account for 200 ÷ 1,000 = 20 percent.

Assign named owners to the consequential accounts. Group smaller projects by what can change their demand together. A ranked share gives evidence of concentration. Inferring a power law needs separate fitting and goodness-of-fit work, and plausible alternatives such as a log-normal can resemble it on a graph.[^ch15_powerlaw]

## Test a change against headroom

| Constructed case | Demand in GPUs | Headroom against 1,030 GPUs |
|---|---:|---:|
| Baseline | 800 + 200 = 1,000 | 30 |
| A shared monitoring requirement | 1,000 + 300 per-application GPUs + 80 for large projects = 1,380 | −350 |
| Large projects grow by 2 percent | 1,380 + 800 × 0.02 = 1,396 | −366 |
| Large projects use 2 percent less | 1,380 − 800 × 0.02 = 1,364 | −334 |

Track arrivals and departures separately from changes in use among continuing projects. At 0.2 GPUs per smaller project, fifty arrivals add 10 GPUs. With twenty departures, the net change is (50 − 20) × 0.2 = 6 GPUs.

## Check for a shared source of error

Run [`python3 examples/portfolio_math.py`](../examples/portfolio_math.py) from the repository root. Its alternative change adds 20 GPUs to the baseline, leaving 10 of the original 30. Compare the script’s aggregate forecast error under independence with its result under shared correlation. Use the result to decide which defaults, shared components, and rollout dates to include in the forecast.

## Assign a response

For a proposed change using more than half the remaining reserve, bring together the platform team, capacity team, and business owner of the affected pool before rollout. Estimate the footprint on the same service assumptions as the baseline. Record when more supply can arrive and which option the owners chose, such as changing the default, staging the rollout, or waiting for supply.

[^ch15_powerlaw]: Aaron Clauset, Cosma Rohilla Shalizi, and M. E. J. Newman, "Power-law distributions in empirical data," *SIAM Review* 51(4), 661–703 (2009), https://doi.org/10.1137/070710111; preprint https://arxiv.org/abs/0706.1062, checked October 3, 2026. Supports the weakness of least-squares fits on logarithmic plots, the maximum-likelihood, goodness-of-fit and likelihood-ratio procedure, the difficulty of ruling out the log-normal, and exponents typically between 2 and 3. It says nothing about the distribution of any computing workload.
