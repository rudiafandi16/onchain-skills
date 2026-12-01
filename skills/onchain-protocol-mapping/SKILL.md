---
name: onchain-protocol-mapping
description: "Use when mapping a new protocol, launchpad or token factory onchain: finding its contracts and versions, enumerating its full token universe, tracing money flow, and writing a reusable reference doc."
---

# Onchain protocol mapping

A repeatable way to go from "there is a new launchpad or protocol" to a verified contract map, a complete token universe and a reference doc that later queries can trust. Works on any EVM chain; examples come from Base, BNB and Robinhood Chain work.

Always write "onchain" (one word).

## Principle

Discover dynamically, then verify against something independent. Hardcoded factory lists go stale and silently drop tokens. One mapping that hardcoded 2 of 6 factory generations missed 41 proxy tokens.

## Steps

### 1. Anchor
Start from one thing known to be real: a token launched through the protocol, a transaction from its UI, or a contract from its docs. Open that transaction and list every contract it touches.

### 2. Find the deployer and all generations
- Identify the deployer EOA (or deployer contract) behind the factory.
- Enumerate everything that deployer created. Each factory generation becomes a row: address, first and last active block, status.
- Establish which generation is currently active and whether older ones still emit.
- Check for integrator patterns: some launchpads deploy through a shared third-party factory and are identified only by an integrator or referrer constant in the event.

### 3. Enumerate the token universe
Try in this order and stop when the count reconciles:
1. Creation traces from each factory.
2. Creation events on the factory or launcher. Check every event signature; one protocol used four different creation event types across versions.
3. Raw logs on the launcher contract by topic0, when tokens are proxies, CREATE2 or vanity-address deployments from a shared factory and have no creation traces of their own.

Record for each token: address, factory generation, creator, block time, creation tx.

### 4. Trace the money flow
Follow one complete lifecycle transaction by transaction (for example auction, migrator, locker, pool manager). Write down:
- where user funds sit at each stage,
- who can withdraw what,
- every fee, its rate, and its recipient.

Verify publicly stated fee splits against actual transfers. Do not copy them from announcements.

### 5. Find where trading happens
- Is there an off-DEX bonding curve phase? If so, generic DEX trade tables miss it.
- After graduation, which venue and which pool type (v2, CL, v4 with a hook)?
- Is the traded token the same address as the auction or launch token? They can differ, and can be on another chain.
- What is the quote asset (ETH, USDC, a protocol token)? This changes pricing logic.

### 6. Revenue method
- Separate accrued from claimed revenue and say which one is reported.
- When fee parameters change over time, use a time-weighted approach rather than applying the current rate to all history.

### 7. Validate
- Token count against the protocol UI, an explorer, or an API.
- Sample tokens that look odd (never traded, deployed in bursts, same creator). A low trading rate can be real: team test deployments and dead launches are common.
- Re-run discovery from the deployer to confirm no generation was missed.
- Confirm any vanity address pattern, since such tokens may need a carve-out from wash filters and blacklists.

### 8. Write the reference doc
File name: `<protocol>_dune_reference.md`. Sections:
1. Summary and verified-on date
2. Contract table (address, role, generation, active range)
3. Events (name, topic0, decode offsets for raw logs)
4. Tables (decoded table names, or the raw-log recipe)
5. Canonical queries (token universe, volume, revenue)
6. Money flow and fee schedule
7. Gotchas
8. Open questions

## When contracts are not decoded
Use raw logs filtered by contract and topic0, and decode with byte offsets. Document the offsets in the reference doc. Submitting contracts for decoding is an option; ask first.

## Checks before calling it done
- Every factory generation is listed with an active range.
- The token count reconciles with an independent source, or the gap is explained.
- Fee rates were observed in transfers, not assumed.
- The doc says what is not covered.
