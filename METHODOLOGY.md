# CostFacts methodology

Method version: 2026-12-21
Public page: https://costfacts.net/en/methodology/

This document describes how every figure on CostFacts (costfacts.net) and in this repository is computed. It follows the calculation engine as deployed on the date above. If this text and the website ever disagree, the website's result page (with its ruleset id) is what was actually calculated; please report the difference.

---

## 1. General rules

### 1.1 Money arithmetic

- All money is computed with arbitrary-precision decimal arithmetic (60 significant digits, round half up), never binary floating point.
- Intermediate values are not rounded. Rounding happens only where a vendor rule rounds (for example a billing block of N seconds, a whole top-up pack, a whole credit).
- Display: amounts are shown with 2 decimals; amounts below $0.01 are shown with 4 decimals.
- Probabilities (retake budgets) use ordinary floating point; money is always derived from whole attempt counts multiplied by exact decimal rates.

### 1.2 Currency, tax

- Results are in USD, before tax. Tax is never calculated.
- Video, LLM and subscription sources publish in USD and are used as published.
- GPU and VPS prices in another currency are converted with the European Central Bank (ECB) euro reference rates: `amount × (USD per EUR) / (X per EUR)`, using the latest reference day available for USD. If the latest ECB rate for that currency is not from the same reference day as the USD rate, or no rate exists, the offer is not converted and is excluded from the ranking (reason shown). The ECB date is shown next to every converted price.
- Workflow builder only: plans priced in EUR are converted with a EUR→USD rate that you type in; without it they stay unpriced.
- Different currencies are never added together without a rate (see Spend Audit).

### 1.3 Evidence labels and freshness

Each price carries one label:

| Label | Meaning |
|---|---|
| Checked on vendor page (`verified`) | We compared the value with the vendor's own pricing page. |
| Source-reported (`reported`) | Taken from an open dataset; not checked by us. |
| Needs recheck (`stale`) | Older than the freshness limit (below). |
| Your input (`user`) | A value you typed. |

**"Checked by source" date.** The date shown under a price is the most recent check date for that offer: the check date published by the source dataset, or the date of our own vendor-page check, whichever is later.

**When a price is stale.** A price is labelled stale when any of these is true:

- it has no check date;
- its check date is older than the source's freshness limit;
- the source itself has not been loaded successfully within that limit.

Freshness limits per source:

| Source | Limit |
|---|---|
| GPU Rental Prices | 48 hours |
| InfraRabbit (free window: VPS, GPU) | 72 hours |
| AIVideoWatch, GenCost, AI Signal, official vendor pages | 7 days |

**Vendor-page checks.** A vendor-page check sets the date to the day of the check, so a `verified` label lasts 7 days for these sources. LLM list prices are rechecked against vendor pages daily. If the source later publishes different terms for the offer, the `verified` label is removed (it goes back to `reported`) until checked again.

**What stale means for results.** A stale price is still shown, marked "Needs recheck", but its option is moved to "needs verification" and is never ranked as the leader (exception: catalogue prices inside the workflow builder, see §2.8). The study files in this repository exclude stale prices completely.

### 1.4 Sources and how they are combined

Sources: AIVideoWatch, GenCost (video and app plans), AI Signal and official vendor pricing pages (LLM API, Groq speech to text), GPU Rental Prices and InfraRabbit free window (GPU, VPS), ECB (exchange rates), GPU Economy (H100 index file). All of them except ECB and vendor pages are CC BY 4.0, and each result credits the sources it used.

- There is no hidden source priority. Each source's offer is kept as its own record and its own option. Our vendor-page LLM prices add models the datasets do not carry; they never overwrite another source's record.
- For subscription plans that more than one source reports, matching values are merged. Where sources disagree on price or included credits, each source's numbers are shown separately, the plan is marked "conflict", and it is not ranked. Numbers are never averaged.
- Source errors: when a dataset repeats the same yearly price on plans of one tool with different monthly prices, the yearly price is kept only on the plan with the lowest monthly price and dropped on the others. The change is journalled as a correction, not as a price change.
- Storage prices: the dataset gives an amount per month without the capacity it covers. We show the unit read on the vendor's page (per GB-month, or the size of the package); without one the price is marked "capacity not stated by the source". Example: https://costfacts.net/en/providers/cloudflare/.
- Ingest guards: if an offer's headline price jumps 100× or more (or falls to 1/100 or less), or its pricing unit changes, it is held back from the site until reviewed. An offer that disappears from a source is withdrawn only after two complete loads in a row without it. Announced future prices are stored with their effective date and are not applied early.

### 1.5 Option status

Every option has:

- **eligibility**: `feasible`, `blocked` (a known violation of your requirements, with the reason), or `unknown` (needs verification: for example the price is stale, a feature is not stated by the source, commercial rights are not confirmed);
- **cost**: `complete` (every mandatory cost is known), `partial` (at least one mandatory cost is unknown; no total is shown), or `conflict` (sources disagree).

The whole result is `complete` when every shown option is complete and feasible, `partial` when any option is partial or needs verification, and `failed` when no option could be priced.

### 1.6 Ranking

1. Only `feasible` options with a complete cost are ranked. Blocked options are listed as excluded with the reason; `unknown` options are listed as "needs verification".
2. Order: lowest value of the calculator's ranking figure (named in each section of §2). Ties in the order are broken by the fresher check date, then by a stable id, but equal costs are reported as a **tie**, and no single winner is named.
3. A `partial` option prevents an overall winner unless its lowest possible cost is already above the cheapest complete option (used in the LLM calculators, where a lower bound is known).
4. When there is a leader, we show the nearest alternative and the difference at which the order would change.
5. Partner commissions are not an input to any calculation or to the order. Free plans and "keep your current plan" remain eligible answers.
6. Different models are compared as scenarios; a lower price never implies equal quality.

### 1.7 Ruleset id

Each result shows `ruleset rs_…` and the calculation time. The id is the first 16 hex characters of a SHA-256 hash over the sorted list of the exact offer versions used, plus the engine version (`aci-pricing-1`). The same id means the same price inputs; a price change gives a new id. A "recheck by" date 7 days after the calculation is attached to each recommendation.

### 1.8 Refusals

Inputs are validated before calculation. Invalid input is refused with code `INVALID_INPUT` and the field name. The engine can also refuse with:

| Code | When |
|---|---|
| `NEGATIVE_QUANTITY` | a quantity below zero |
| `DENOMINATOR_NOT_POSITIVE` | a "per N units" denominator or pack size ≤ 0; no requests in the length groups |
| `INCONSISTENT_USAGE` | cached + cache-write tokens exceed the input of a request |
| `RATE_CONFLICT` | two pricing rules apply to the same usage without a documented priority |
| `AMBIGUOUS_RETRIES` | both an acceptance rate and attempts per accepted output are given |
| `DEPENDENCY_CYCLE` | workflow steps depend on each other in a loop |

Warnings (shown with the result, not refusals) include `STALE_DATA`, `FX_MISSING`, `UNPRICED_MANDATORY`, `NEED_REQUEST_DISTRIBUTION`, `LATENCY_CONSTRAINT`, `ACCEPTANCE_UNKNOWN`, `ZERO_ACCEPTANCE`, `QUOTA_EXCEEDED`, `CAPACITY_EXCEEDED`, `SEARCH_BOUNDED`, `REQUIRES_VERIFICATION`, `UNIT_CONVERSION_MISSING`, `CUSTOMER_COHORT_UNKNOWN`, `KV_LAYOUT_UNKNOWN`, `SHARDING_OR_PRECISION_UNKNOWN`.

### 1.9 The figures on a result

| Figure | Meaning |
|---|---|
| Pay now | Additional cash needed to finish the batch: a full monthly or annual plan charge, pay-as-you-go usage, or whole top-up packs. |
| Usage cost | Cost of the usage itself. For a plan, the share of the plan's credits this batch uses; this share is not a charge and is never added to the plan price. |
| Monthly equivalent | Annual upfront ÷ 12, or the monthly total. An annual plan charges the full amount upfront. |
| Renewal | What is charged next cycle unless you cancel. |
| Horizon / 12-month cost | Total over the stated horizon. |
| Per unit | Per accepted clip, per request, per session, per resolved conversation, etc. Each is defined in its section below. |

---

## 2. Calculators

### 2.1 AI video batch

**Inputs:** number of accepted clips (1–100,000), seconds per clip (1–600), resolution, audio (required / not needed), optional model, new or existing customer, retakes, billing cycle for plans, commercial use. Existing customers can also enter their credits left, credits per clip, a top-up pack (size, price), an expiry date and a pay-per-clip alternative, and can allow splitting the batch.

**Takes (retakes).**

- Default: one paid take per clip. A warning says retakes are not budgeted.
- Attempts per accepted clip `a` (your estimate): `takes = a × N`.
- Acceptance rate `p`: `expected takes = N / p`. A safe budget for confidence `q` (50–99%, default 90%) is the smallest whole `T` with

  ```
  P(Binomial(T, p) ≥ N) ≥ q
  ```

  and is shown as `T × price per take`. With `p = 0` or `p > 1` there is no result (`ZERO_ACCEPTANCE`). Results with an acceptance rate are labelled "scenario".

**Pay-per-second API option** (for the chosen resolution and model):

```
billed seconds  = seconds, rounded up to the vendor's billing block, then raised to any minimum
price per take  = billed seconds × rate per second
pay now (usage) = takes × price per take
per accepted    = takes per clip × price per take
```

A requested length is never rounded to a different allowed length. If the vendor only offers fixed lengths and yours is not one of them, the option is excluded and we suggest segment combinations (for example 8+8 s trimmed). Audio: if you need audio, an option without audio is excluded and one with unstated audio needs verification. If you do not need audio and the same provider and model is listed with and without audio, only the cheaper variant is kept. Any minimum top-up of the vendor is not in our data.

**Subscription plan option** (new customers; the credit rate must link to a specific plan price, otherwise excluded):

```
credits per take = ceil(credits per second × seconds)
credits needed   = credits per take × ceil(takes)
pay now          = monthly price, or annual upfront price
usage cost       = pay now × credits needed / included credits      (monthly)
                 = pay now × credits needed / (included credits × 12) (annual)
per accepted     = pay now / N
```

If the credits needed exceed the plan's monthly included credits, the plan is excluded (top-up prices are not in our data). Plans without the price for the chosen cycle are excluded. With commercial use, plans without commercial rights are excluded and plans where it is not stated need verification.

**Existing plan (your balance):**

```
deficit = max(0, takes × credits per clip − credits left)
pay now = ceil(deficit / pack size) × pack price
```

Without a pack price, the option is excluded when the balance does not cover the batch. Your subscription is treated as already paid.

**Splitting** (only when you allow it and entered an existing plan): for every `k` from 0 to N (above 10,000 clips, `k` is sampled in even steps instead of checking every value), `k` clips use your plan and `N − k` use the pay-per-clip option (your price, or the cheapest feasible catalogue API). Your coordination cost is added when both sides are used. The cheapest split is shown when it is a real split, and so is the coordination cost at which splitting stops paying off:

```
break-even coordination cost = best single-channel cost − (cost A + cost B of the best split)
```

**Ranking figure:** pay now.

### 2.2 LLM API

**Inputs:** requests per month, either an average request (input and output tokens, optional largest input) or up to 20 length groups (share of requests, or a call count, per group), cached-input share, cache-write tokens per request and their lifetime (5 min / 1 h), batch share and optional maximum wait, optional router top-up fee, optional paid tool calls, optional model.

**Per call.** Each call is priced on its own:

```
cost of one call = Σ over token kinds (tokens × rate per 1M) / 1,000,000
token kinds: uncached input, cached input, cache write (5 min / 1 h), output
cached input = round(input × cached share)
uncached     = input − cached − cache-write tokens
```

**Tiers above an input threshold.** If a model charges more above an input size, the tier is chosen per call from that call's own total input (uncached + cached + cache writes), never from an average over many calls. Cache-write and batch prices above a threshold are not in our data; calls that need them leave the option partial.

**Length groups.** Shares must add up to 100% (±0.1 pp). Calls are split by largest remainder, so whole calls add up exactly to the request count.

**Average only, and the model has a threshold.** If more than one request is entered and only an average is known, we cannot tell how many requests cross the threshold. The option is shown as partial, with no total (`NEED_REQUEST_DISTRIBUTION`):

- when the largest input you entered is above the threshold; or
- when you entered no largest input and the total input of all requests (requests × average input) is above the threshold.

Enter the largest request or a length distribution to get a total. While partial, the lowest possible cost (base rates) is used only to decide whether the option could still beat the leader.

**Caching.** If you use cached input or cache writes and our data has no price for them on a model, that model is excluded. We also show the number of reads within the cache lifetime needed for caching to pay off:

```
reads > (write multiple − 1) / (1 − cached-read multiple)
multiples relative to the uncached input rate
```

**Batch.** With a batch share and no maximum wait, `round(calls × batch share)` calls in each group are priced at the model's batch rates. If a model has no batch price, all its calls are priced at real-time rates and this is noted. If you set a maximum wait, batch pricing is not applied at all (no batch completion time is confirmed in our data), and all calls are real-time (`LATENCY_CONSTRAINT`).

**Model limits.** A model is excluded if the largest request's output exceeds its maximum output, or input + output exceeds its context window.

**Totals.**

```
usage (per month)  = Σ call costs + tool calls × your price per call
monthly equivalent = usage × (1 + router fee)
pay now            = usage × (1 + router fee), or your top-up × (1 + fee) if entered
12 months          = monthly equivalent × 12   (constant volume and price)
per request        = usage / requests
```

**Ranking figure:** usage per month. **What would change the choice:** the output length per request (or output/input ratio) at which the nearest alternative becomes cheaper. Because tiers depend on input only, this cost is linear in output.

### 2.3 Agents

**Inputs:** sessions per month, turns per session, input tokens on the first turn and growth per turn (or a per-turn list), output per turn (or a list), model calls per turn, optional turn cap, retry factor (1–10), paid tool calls, optional resolution rate.

```
input on turn t      = first-turn input + growth × (t − 1)     (or your list)
each turn            = sessions × calls per turn calls, priced as in §2.2 with the tier chosen per turn
token cost           = Σ turns × retry factor
monthly total        = token cost + tool calls per session × sessions × price per call
per session          = monthly total / sessions
per resolved session = monthly total / (sessions × resolution rate)
```

All agent input is priced as uncached. With a turn cap, the cost of a session that runs to the cap is shown separately. A per-turn list is never extrapolated beyond its length. Unless you choose a model, the 8 cheapest complete models are shown (adjustable 1–30). Models missing a needed rate are listed as excluded. **Ranking figure:** monthly total.

### 2.4 RAG

**Inputs:** documents and tokens per document, new documents per month, queries per month, embedding tokens per query, context and output tokens per answer, and your prices for embeddings (per 1M tokens), vector store (per month) and reranking (per month). We have no catalogue for embedding, vector-store or reranking prices yet; these are always your inputs.

```
one-time   = documents × tokens per doc × embedding rate / 1M
recurring  = (new docs × tokens per doc + queries × query tokens) × embedding rate / 1M
             + vector store + reranking + generation
generation = queries × cost of one answer call (§2.2, context as uncached input)
pay now (first month) = one-time + recurring
12-month cost         = one-time + 12 × recurring
per query             = recurring / queries
```

Until you enter the missing prices, no totals are shown. Models are then ordered by generation cost only, since your entered costs are the same for every model. **Ranking figure:** 12-month cost.

### 2.5 GPU rental

**Inputs:** GPU model, form factor (SXM / PCIe / NVL / not stated / any), memory per GPU, number of GPUs, productive hours, utilization (share of billed time that is productive), rental types to include, whether interruptions are allowed, checkpoint overhead, region, deadline, optional storage and egress with your prices.

```
billed hours  = productive hours / utilization
              (+ checkpoint overhead % on interruptible capacity)
listings      = ceil(GPUs needed / GPUs per listing)      (one per GPU if not stated)
rental        = listings × billed hours × hourly rate in USD
pay now       = rental + storage + egress                 (storage/egress at your prices)
per productive hour = pay now / productive hours
```

- Fractional hours are priced pro rata; a provider's per-started-hour or minimum-term rule is not modelled.
- `730 h × rate` is shown only as an estimate, never as a monthly cap.
- Spot and other interruptible capacity is excluded unless you allow interruptions. When allowed, the price is a scenario without interruptions; lost work and waiting are not estimated.
- An option that misses your deadline (billed hours > deadline) is excluded.
- An option needs verification if its price is stale, if it is reserved capacity (term not in our data), or if you need more than one GPU and the source does not state the GPUs per listing.
- If you request a memory size and the source does not state it, the listing is excluded.
- A storage or egress quantity without a price makes the option partial.

Listings are grouped by chip, form factor, memory and rental type. SXM, PCIe, NVL and "not stated" are never merged. When results fall into more than one group, we show the cheapest complete option in each group and name no overall winner. **Ranking figure:** pay now (within a group).

**GPU memory fit** (inference only): a lower bound, never a guarantee.

```
weights  = ceil(parameters × bits / 8)
KV cache = 2 × layers × KV heads × head dim × bytes per value × Σ tokens
           (per sequence, rounded up to the block size if given; standard grouped-query attention only)
minimum  = weights + KV cache + your runtime overhead
```

The result is "does not fit" if the minimum exceeds the card (or all cards together). With several cards, a fit is checked per device only from a sharding plan you enter. Total memory is not proof of fit. Other attention layouts, CPU offload, training and fine-tuning give "unknown". The maximum context for one card is solved from the same formula.

**API vs dedicated GPU.** Inputs: tasks per month, your API price per task (or a catalogue model with tokens per task at standard rates, for untiered models only), a dedicated server per replica (your monthly price, or a catalogue GPU × hours per month), extra cost per task on the server, and measured capacity per replica.

```
API       = fixed + price per task × tasks
dedicated = ceil(tasks / capacity) × monthly per replica + marginal × tasks
break-even tasks Q* = (F_dedicated − F_api) / (m_api − m_dedicated), only when m_api > m_dedicated
```

Without a measured capacity, no savings claim is made and no winner is named. A replica ladder shows the leader in each replica range (up to 200 replicas).

### 2.6 VPS and storage

**VPS.** Inputs: minimum vCPU, RAM and disk, region, allocated hours in each billing month (1–36 months), optional IPv4 price, backup %, traffic (out, included, overage per TB), other monthly extras. Plans meeting or exceeding the minimum spec are priced:

```
monthly-priced plan: compute = monthly price × months
hourly plan:         compute per month = hourly rate × allocated hours, capped at a documented monthly cap if one exists
backups              = compute × backup %
traffic              = max(0, out − included) × overage per TB × months
total                = compute + backups + IPv4 + traffic + extras
monthly equivalent   = total / months
```

Hourly plans are billed while allocated, even when stopped. Without a documented cap, `hours × rate` is labelled an estimate. If IPv4 is needed and its price is unknown, the plan needs verification; traffic above quota without your prices makes it partial. **Ranking figure:** total over the entered months (25 lowest shown).

**Storage + egress.** Rates are your inputs only; we do not store vendor storage prices for this calculator.

```
GB-months  = GB × months
           or, if objects are deleted early, GB × max(days stored, minimum days) / 30
total      = GB-months × rate + egress GB × rate + reads/writes (millions) × rate
```

1 GB = 10⁹ bytes. An announced rate change that you enter is applied by customer start date. If the start date is unknown, a range is shown, not a total (`CUSTOMER_COHORT_UNKNOWN`). **Ranking figure:** total over the period.

### 2.7 Subscriptions (one tool's plans)

**Inputs:** tool, monthly need (in credits/units, or clips × credits per clip, which you enter or which we read from a listed clip cost, rounded up to whole credits), seats, cycle (monthly / annual / both), active months per year (1–12), commercial use, optional manual and auto top-up packs. Existing customers also enter their plan, credits used this cycle, balance and expiry.

**New customer**, for every paid plan × cycle × top-up mode:

```
need       = units per month × seats; included = included credits × seats
top-ups    = cheapest whole-pack combination covering max(0, need − included)
monthly:   pay now = seats × price + top-ups
           horizon = (seats × price + top-ups) × active months
annual:    pay now = seats × annual upfront + top-ups
           horizon = seats × annual upfront + top-ups × active months
annual break-even (months) = ceil(annual upfront / monthly price)
```

- Without a top-up price, a plan whose credits do not cover the need is excluded.
- Credits are assumed to reset monthly; rollover is never assumed.
- If a source lists only an annual monthly-equivalent price, the upfront is derived as 12 × that amount and flagged for confirmation.
- Free plans are listed with whether they fit; they are not ranked.
- Seats multiply price and credits; team pricing is not in our data.

**Existing customer:** "keep and top up" (your current cycle is treated as paid; only top-ups count now) is compared with "upgrade now at the full monthly price" (proration is not in our data). If you entered an expiring balance:

```
usable before expiry = min(balance, floor(monthly need / 30 × days left))
```

**Ladder:** the volumes at which the cheapest plan changes, evaluated on a grid up to `max(2 × largest included, 2 × need, 10)` units. Plans with conflicting sources or a different unit are left out.

**Ranking figure:** horizon (active months, default 12).

**Cost per second across apps** (https://costfacts.net/en/use-cases/ai-video-subscription-cost-per-second/), for 1080p video:

```
per second       = monthly plan price × credits per second / credits included per month
seconds included = credits included per month / credits per second   (rounded down)
```

- The figure holds only if the whole monthly allowance is used; the payment is always the full plan price.
- Credit rates come from AIVideoWatch and are used only when the source read them from the vendor: the vendor's pricing table or the credits the vendor's app shows. A rate copied from another tier is left out.
- Also left out: prices older than 7 days, rates without a link to a specific plan, and plans whose sources disagree on price or credits.
- The date shown is the older of the two checks, the credit rate and the plan price.
- One row per app, its cheapest plan and model. Rows are ordered by cost per second. Different models are price scenarios, not equal quality.

### 2.8 Workflow builder (including n8n / Make)

A workflow is a set of steps with dependencies (cycles are refused). Each step repeats at a level:

```
once, per month          → 1
per brief, accepted, run → N (outputs)
per attempt              → N × attempts
per selected             → ceil(N × attempts × selected share)
quantity                 = level count × quantity per level
```

A step can take its quantity from another step; a unit change needs your conversion factor (`UNIT_CONVERSION_MISSING`). A step is priced by your rate (`quantity / per × rate`), a fixed amount per period, a catalogue per-second video API price, or units on a shared plan.

**Shared plans** (for example a Make or n8n account): all steps using one plan are added up first, then priced once:

```
plan cost = plan price + cheapest top-up packs covering max(0, units − included)
```

If you leave a top-up price empty and the plan has a published markup rule, it is derived as `plan price / included × pack size × markup`, and flagged. A plan whose need exceeds its included units and that has no top-up makes that configuration infeasible. The automation template counts Make at 1 credit per module run (5 modules per run) and n8n at 1 execution per run. n8n plan values are prefilled from n8n's public pricing page. Make prices are not prefilled.

**Totals** (period = batch: horizon 1; period = month: horizon 12):

```
pay now = one-time steps + recurring steps + plan charges (annual plans: upfront + top-ups)
horizon = one-time + recurring × periods + plans over the horizon
human fallback (optional) = (1 − pass rate) × N × your cost per failure
per accepted output = period total / expected completed outputs
```

Any required step without a price makes the configuration partial (no total). Optional unpriced steps are listed as not included. **Search:** every combination of step choices is evaluated when there are at most 50,000. Above that a beam search (width 100) is used and the result is labelled "not proven optimal" (`SEARCH_BOUNDED`). The cheapest-per-step ("greedy") configuration is shown for comparison. A catalogue price used in a step keeps its evidence label, but a stale label does not remove the configuration from the ranking. **Ranking figure:** horizon.

---

## 3. Spend Audit

- **Local only.** The CSV is read and parsed in a Web Worker inside your browser tab. File contents are not uploaded, stored or put into the URL. "Clear" discards the file and results.
- **Limits:** 10 MB and 100,000 data rows. The delimiter (comma, semicolon or tab) is detected from the header line. Formulas are never executed.
- **Columns.** Canonical fields: `period_start`, `period_end`, `provider`, `sku`, `quantity`, `unit`, `currency`, `billed_cost`, `effective_cost`, `charge_type`, `line_id`, `invoice_id`. A mapping is suggested from header names, including FOCUS 1.x names (`ChargePeriodStart`/`BillingPeriodStart`, `ChargePeriodEnd`/`BillingPeriodEnd`, `InvoiceIssuerName`/`ServiceName`/`ProviderName`, `SkuId`/`SkuPriceId`, `ConsumedQuantity`/`PricingQuantity`, `ConsumedUnit`/`PricingUnit`, `BillingCurrency`, `BilledCost`, `EffectiveCost`, `ChargeCategory`/`ChargeClass`, `InvoiceId`). You confirm the mapping before processing.
- **Required:** period start, provider, currency, and billed or effective cost.
- **Row checks.** A row is rejected (with its row number and reason) if the period start is not an ISO date, the currency is not a 3-letter code, the provider is missing, there is no amount, or an amount or quantity is not a plain decimal. Currency, dates and units are never guessed. Negative values are kept.
- **Replays.** A row is removed as an exact replay only if invoice id, line id, billed and effective amounts are all identical to an earlier row. Identical amounts on different lines are kept.
- **Totals** per provider and currency: charges, credits and refunds (negative billed amounts), billed net, effective cost. Billed and effective cost are separate views and are never added together. Currencies are never added together.
- **Structure only.** If no row has SKU, quantity and unit together, we show where money went but make no switching-savings claim.
- **Reconcile.** For each invoice id you can enter the invoice total. `difference = invoice total − signed sum of its lines`. Only a zero difference is marked "matches". Any other difference means the export is incomplete, and no full-bill saving is claimed.
- **Payback** of switching (your inputs; horizon 1–60 months):

  ```
  monthly difference = now − (alternative + extra work)
  cumulative(0)      = − one-time migration
  cumulative(m)      = cumulative(m − 1) + monthly difference   (from the first month you can switch; 0 before)
  pays off in        = first month m ≥ first switch month with cumulative(m) ≥ 0
  ```

- **Export:** a CSV of aggregated totals only (provider, currency, totals, row counts). Cells that start with `=`, `+`, `-`, `@` are neutralised.

---

## 4. Datasets in this repository

### 4.1 H100 SXM weekly index (`data/gpu_h100_sxm_weekly_index.csv`)

This file is copied from **GPU Economy** (gpueconomy.com, CC BY 4.0) without recalculation. CostFacts does not compute it. As published by GPU Economy, it covers listed on-demand H100 SXM prices in USD per GPU-hour across provider–region pairs, and excludes spot, reserved and marketplace-minimum prices. Columns:

| Column | Meaning |
|---|---|
| `week_start` | Monday of the week |
| `vintage` | `final` or `provisional` (the latest week can still change) |
| `usd_per_gpu_hour` | median of that week's quote set (the set changes week to week) |
| `quotes`, `providers` | number of quotes and providers in the week |
| `index_base100` | chained index of matched adjacent-week pairs, first week = 100 |
| `p25_…`, `p75_…` | lower and upper quartile of the week's quotes |
| `receipt` | GPU Economy's per-week input file |

The median and the chained index answer different questions and can move in opposite directions. Over the 13 final weeks in the file, the median fell while the index rose, as the provider set grew. The index is therefore not `median / first median`. We checked the aggregates against GPU Economy's history file. We did not rebuild each week from its quotes. Weekly granularity and inclusion rules are GPU Economy's; see their site for the full method.

### 4.2 Entry price vs per-second rate (`data/entry_price_vs_rate.csv`)

Computed by CostFacts from AIVideoWatch and GenCost data (method `entry-vs-rate-1`, time in `computed_at`). For one 10-second clip, grouped by model × resolution × audio setting:

```
API option:  rate per second = listed rate;  pay to start = rate × 10 s   (only if 10 s is an allowed length)
Plan option: rate per second = credits per second × (monthly price / included credits)
             pay to start   = monthly price   (only if the clip's credits fit in the included credits)
```

Only groups with at least two providers are kept. Stale prices and offers without a stated resolution are excluded. `diverges = true` when the lowest-rate option needs a larger payment to start than the lowest-entry option. The file counts offer groups. It is not a share of users or of the market, and it does not compare quality. The export refuses to run if any input source is not CC BY.

### 4.3 Subscription plan price stability (`data/subscription_plan_price_stability.csv`)

From GenCost daily snapshots (CC BY 4.0 rows only), 32 days per plan: number of days observed, adjacent-day comparisons, string and numeric changes of the monthly price (up/down), distinct monthly values, variants of quota, unit and promo text, and dates of numeric transitions. The `review` column records whether a real price event was inferred.

---

## 5. What we do not do

- We do not measure or compare output quality, speed or reliability, and we do not rank "the best AI". Different models are price scenarios only.
- Prices are list prices as published by vendors or reported by the sources on the dates shown. Negotiated, regional, tax-inclusive, promotional-cohort and account-specific prices are not included unless you enter them.
- Minimum top-ups, setup fees, minimum terms, proration and refund terms are generally not in our data. Where they matter, the result says so.
- Availability is shown only when a source reports it. A listing is not proof that capacity is available.
- We do not publish price forecasts.
- **Always confirm the price on the vendor's page before you buy.** Report errors at https://costfacts.net/en/corrections/.

Data in this repository: CC BY 4.0. Credit CostFacts (costfacts.net) and the original sources (AIVideoWatch, GenCost, GPU Economy).
