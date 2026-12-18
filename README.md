# CostFacts open data

Small, citable datasets about what AI work actually costs, from [CostFacts](https://costfacts.net). Every file keeps the source and licence of the data it is built from.

> Snapshot of 16 Dec 2026. Live, dated prices and calculators: **[costfacts.net](https://costfacts.net/en/)** — e.g. [what 1,000 AI video clips cost](https://costfacts.net/en/use-cases/ai-video-1000-clips-per-month/), [LLM API cost for 10,000 requests](https://costfacts.net/en/use-cases/llm-cost-10000-requests-per-month/), [GPU rental for 24 hours](https://costfacts.net/en/use-cases/rent-gpu-for-24-hours/).

## Files

| File | What it is | Based on | Licence of the input |
|---|---|---|---|
| `data/entry_price_vs_rate.csv` | For one 10-second clip, per model × resolution × audio group: the option with the lowest per-second rate vs. the option with the lowest payment to start, and whether they differ. | AIVideoWatch and GenCost open datasets, recalculated by CostFacts (see `data/SOURCES.json`) | CC BY 4.0 |
| `data/subscription_plan_price_stability.csv` | 32 days of observations per subscription plan: price changes, quota and unit text variants. | GenCost | CC BY 4.0 |
| `data/gpu_h100_sxm_weekly_index.csv` | Weekly H100 SXM on-demand list-rate index (base 100), quotes, providers, quartiles, with a receipt link per week. | GPU Economy | CC BY 4.0 |

## Method notes

Full method for every calculator and index on the site: **[METHODOLOGY.md](METHODOLOGY.md)**. Changes: [CHANGELOG.md](CHANGELOG.md).


- `entry_price_vs_rate.csv`: an API option costs rate × 10 s (only when 10 s is an allowed length); a plan option costs the plan price to start. Groups need at least two providers; stale prices are excluded. It counts offer groups, not users or the market, and does not compare quality. Method version in the `method` column; computation time in `computed_at`.
- Prices are list prices in USD before tax as published by the sources on the dates given. Always confirm with the vendor.

## Not included (by rule)

No Artificial Analysis, ComputeTick, InfraRabbit LLM, Epoch AI / Rahil Mittal data, no raw vendor price lists, no user data.

## Licence and attribution

Data in this repository: CC BY 4.0 (see `LICENSE`). When you use it, credit **CostFacts (costfacts.net)** and the original sources:
AIVideoWatch (aivideowatch.com), GenCost (getgencost.com), GPU Economy (gpueconomy.com) — all CC BY 4.0.

## Cite

See `CITATION.cff`.
