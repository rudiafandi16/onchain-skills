---
name: dex-volume-and-launch-metrics
description: "Use when measuring DEX volume, organic vs wash trading, VWAP price, pool TVL, CEX vs DEX comparisons, or incentive vs revenue ROI for token launches and ve(3,3) pools."
---

# DEX volume and launch metrics

Method notes for onchain volume and launch-performance numbers that hold up when published. Always write "onchain" (one word).

## 1. Fix the scope before writing SQL

State five things up front and repeat them in the dashboard text:
- **Universe**: which tokens, and how the list is built.
- **Cohort**: any restriction (for example only tokens created this year).
- **Venues**: which DEXes and pool types are counted.
- **Window**: start anchor and length.
- **Grain**: day, epoch, program.

## 2. Pool universe

- Key discovery on the token contract, not on hardcoded pool addresses. New pools appear constantly.
- Apply a quote whitelist (for example ETH, WETH, USDC, USDT, cbBTC) so junk pairs do not inflate volume.
- Where an issuer publishes a live token list through an API, read it instead of maintaining a list by hand.
- Hardcode a pool only when the study is about that specific pool.

## 3. Organic volume: layered wash filter

Investigate a spike before filtering it. Some spikes are one legitimate whale.

Wash wallets come in opposite shapes, so one condition cannot catch them. Use shared gates plus an OR of shapes.

**Layer 0, wallet shape** (grain: wallet per launchpad, whole window)
- Gates, both required: touches many tokens overall (start at 20 or more) and ends flat, net to gross under 0.10.
- Then either shape:
  - `wide_farm`: many tokens in a single day (start at 15 or more), moderate trade sizes.
  - `deep_churn`: few tokens, dust-sized median trade (start at under 100 USD), very high trade counts.

**Layer 1, bot heuristics** (grain: wallet)
- More than 5 legs per transaction (routers, arbitrage, sandwich legs).
- Active more than 18 hours a day on 3 or more days (always-on market makers).
- Blind spot: short single-pool operations pass untouched.

**Layer 2, round-trip churn** (grain: wallet, token, day)
- Volume above 250k USD, 50 or more legs, and absolute buy minus sell under 5 percent of volume.
- Day grain matters. Over months every active trader looks balanced.

**Layer 3, concentration guard** (grain: token, day)
- Token-day volume above 1M USD and the top 3 wallets hold more than 80 percent. Exclude only those top 3.
- Highest false-positive risk (thin real launches). Tune the volume floor, not the ratio.

**Rules for applying it**
- Scope each exclusion to where the evidence was found (wallet plus launchpad or venue). A chain-wide exclusion deletes legitimate volume elsewhere.
- Use `NOT EXISTS`, not a left join, so a wallet on several pads cannot fan out rows.
- Blacklist by token address. Symbols and pair names are spoofable.
- Add carve-outs for known legitimate patterns (for example issuer tokens with vanity addresses).
- The numbers above came from Base launchpad data in 2026. Recalibrate against percentile distributions for a new chain or year, and keep a `shape` column for audit.
- Publish the filter as part of the method. Report filtered and unfiltered totals when the gap is large.

## 4. Price

- Hourly VWAP per venue: sum of USD volume divided by sum of token amount.
- Combine venues with `UNION ALL` on the same hourly grid, then compute the spread.
- Native ETH pools are priced through WETH.

## 5. TVL, fees and efficiency

- Do not compute volume over TVL unless both cover the same pool set. Top-pool TVL against all-pool volume is not a ratio worth publishing.
- Derive fee tiers from onchain data. If a fee was set by hand from a UI, label it as manual.

## 6. CEX vs DEX and event studies

- Anchor windows on TGE or listing time and use the same length on both sides (first 14 or 30 days).
- For before and after comparisons, use equal windows on each side of the event.
- Pull CEX volume and order books from public exchange APIs on a schedule and store snapshots. Order book depth cannot be backfilled later.
- Freeze a project's numbers when its window closes. Only live projects are recomputed.

## 7. Incentive vs revenue (launch programs on ve(3,3) DEXes)

Define each term on the dashboard, because definitions differ between studies:
- **Incentive (cost)**: USD value of incentives the project provided. State whether it is counted at deposit or as it streams.
- **Revenue**: state exactly what is counted (for example emissions directed to the pool) and whether trading fees are in or out.
- **ROI** = (Revenue - Incentive) / Incentive.
- **Return multiple** = Revenue / Incentive, shown with an "x" suffix so it is not confused with ROI.
- **Day 0**: state the anchor (deposit time or stream start). Cumulative and ROI views should share one anchor.
- **Window**: a program scorecard uses a fixed start to end window. A continuous per-project breakdown keeps running, and the two are not expected to match.
- **Breakeven**: the first day or epoch where cumulative revenue meets cumulative incentive.

Mechanics change between protocol versions (lump sum per epoch vs daily streaming). When they do, keep the old version as a frozen archive and build the new one separately instead of forcing both into one query. Use the protocol's current naming for launch types.

## 8. Before publishing

- Totals reconcile with an independent source, or the gap is explained.
- Unique counts are not summed across periods.
- The method note lists scope, filters, sources and known blind spots.
