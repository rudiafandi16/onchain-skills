---
name: dune-query-workflow
description: "Use for any Dune (Trino SQL) work: writing, debugging or optimizing queries, building dashboards or materialized views, or cutting credit usage, especially through the Dune MCP tools."
---

# Dune query workflow

How to write, run and maintain Dune queries for onchain analytics without wasting credits. The method is the durable part. Table names, tool names and account quirks are listed at the end with a date; re-verify them before relying on them.

## Ground rules

- Always write "onchain" (one word) in SQL comments, dashboard copy and replies.
- Scratch and test queries are always temp. No need to ask.
- Before creating a main query, ask whether it should be temp or saved.
- Credits are a standing constraint. Before any heavy scan, say roughly what it will cost and whether a cheaper route exists. Never re-run an expensive query just to look at it; fetch the cached result.
- Do not edit, execute or schedule anything on a live dashboard unless asked.

## Workflow

1. **Read before writing.** Pull the existing SQL without executing it. Check what the query actually does, not what its title or description claims.
2. **Find the tables.** Look up decoded tables by contract address first; fall back to keyword table search. If nothing is decoded, use raw logs filtered by contract and topic0.
3. **Check the columns.** Confirm partition and date columns exist on that table before filtering on them (not every table has `block_date`).
4. **Prototype narrow.** One to three days of data, a handful of addresses, as a temp query.
5. **Execute, then fetch results** with a generous timeout (120 to 180 seconds has been reliable).
6. **Validate.** Row counts, a spot check against an explorer or the protocol UI, and a fan-out check on every join (does the row count grow after the join?).
7. **Promote.** Widen the window only after the narrow version is right. If the save or update is refused (ownership or context restrictions), hand over the complete SQL for manual paste instead of retrying.

## Cost patterns

- **Make filters prunable.** Use literal values: `blockchain IN ('base')`, `project IN (...)`, and a literal date or month bound. A subquery or a join condition in place of a literal filter disables partition pruning.
- **Filter first, label later.** Put token addresses in a literal `IN (...)` list in WHERE, then join the small label CTE afterwards. `JOIN ... ON (bought = addr OR sold = addr)` blocks pushdown. This rewrite took a 12-month multi-chain volume query from about 150 to about 60 credits.
- **Freeze what is finished.** Closed windows (ended programs, past epochs, archived protocol versions) go into a materialized view or an uploaded dataset. Only the live window is computed on refresh.
- **One base, many charts.** Point every visualization on a dashboard at one shared result rather than separate heavy queries.
- **Parent and child queries.** A `query_<id>` reference re-executes the parent inline when the parent's cache has expired. Schedule or refresh the parent so children stay cheap.
- **Rollups.** Build weekly and monthly views from a daily or wallet-grain base, not by re-running the filter logic per period. Unique-wallet counts are not additive across periods.
- **Realtime dashboards.** When a dashboard must be fresh on every refresh, skip materialized views and keep the query light enough to run live.
- **Hardcode or discover?** Hardcode a pool address when several pools exist for one pair and only one is wanted. Use discovery (factory events, token-keyed lookups, a live API list) when the universe keeps growing.
- **Derive, do not assume.** Fee tiers, take rates and similar parameters should come from onchain events, not constants typed into the SQL.

## External data inside SQL (http_get)

- Wrap every call in `TRY()`.
- Many calls on one dashboard cause errors and rate limits on shared IPs. When that happens, move the fetch into a scheduled job outside Dune that uploads a table.
- GeckoTerminal: single-pool endpoint for one price; multi-pool endpoint (up to 30 addresses) for registries; `reserve_in_usd` is a workable TVL source.
- Building addresses for a URL: `'0x' || lower(to_hex(pool))` on the way out (`to_hex` drops the prefix), `from_hex(substr(address, 3))` on the way back.
- CoinGecko: the API `id` is not the URL slug. Verify it from the "API ID" field. Split long `ids=` lists across queries to avoid silent drops and 429s.
- Third-party datasets and community queries stop updating without notice. Record the source next to the query and name a fallback.

## What every finished query carries

A header comment with purpose, grain, sources, assumptions and known blind spots. Dashboard text must state cohort restrictions and method in plain words (for example "tokens created in 2026 only", "top pool TVL only").

## Known specifics (as of December 2026, verify before use)

- Execution flow via MCP: execute by id, then get execution results. Get-query returns SQL without executing. Table search by contract address is the most reliable way to find decoded tables.
- `dex.trades` on Base needs `project IN (...)` plus a `block_month` or `block_date` bound to prune.
- `base.creation_traces` has no `block_date`; filter on `block_time`.
- Uniswap v4 on Base: pools from `uniswap_v4_base.poolmanager_evt_initialize`, swaps from `poolmanager_evt_swap` filtered by `id` (bytes32). Native ETH pools have `currency0` = zero address; price them through WETH. GeckoTerminal addresses v4 pools by pool id on dex `uniswap-v4-base`.
- Aerodrome Slipstream: swaps in `aerodrome_base.clpool_evt_swap`, pools from `aerodrome_base.clfactory_evt_poolcreated`.
- PancakeSwap Infinity: `clpoolmanager_evt_swap`.
- `dex_sui.trades` stores coin types with lowercased module and struct names; matching onchain casing returns zero rows.
- `balances_base.*` tables have appeared in the catalog but failed at execution; use GeckoTerminal reserves for pool TVL.
- Account quirks: queries owned by team 34390 have not been writable through MCP updates (manual paste needed); team 205777 queries have been. Query creation has sometimes been blocked in user context.
