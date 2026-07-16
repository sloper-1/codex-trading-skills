---
name: validate-trading-backtest
description: Validate algorithmic-trading strategies and backtest, Hyperopt, walk-forward, paper-trading, strategy-comparison, and live-promotion results with fail-closed controls for data leakage, survivorship bias, finite capital, fees, execution, robustness, and reproducibility. Use whenever Codex designs, runs, reviews, compares, tunes, or approves a trading strategy or reports simulated performance; do not trigger for general finance discussion without a strategy test.
---

# Validate Trading Backtest

Treat simulated profit as an unverified claim. Validate implementation and data before interpreting performance.

## Resolve policy

1. Search the working project for `AGENTS.md` and policy/checklist files.
2. Read project backtest and strategy checklists first; read detailed guides only for applicable or unclear items.
3. Apply project thresholds and exchange-specific rules when they are at least as strict as this skill.
4. Otherwise apply [references/default-policy.md](references/default-policy.md).
5. Never silently invent missing fee, capital, universe, or execution assumptions. Mark the result `FAIL_CLOSED` when required evidence is missing.

## Select validation depth

Use the cheapest level that answers the request, then escalate only when warranted.

- **Preflight**: Before execution, inspect hypothesis, signal timing, data availability, finite-capital design, costs, and manifest plan. Do not run parameter sweeps.
- **Research**: Run a small preregistered baseline and broad variants. Include realistic costs, next-available-bar execution, finite capital, temporal diagnostics, concentration, and basic stress tests. Label all viewed data as research/IS.
- **Promotion**: Run the complete project gate, including untouched OOS or sealed holdout, walk-forward, cost and delay stresses, parameter sensitivity, concentration, liquidation/capacity analysis, reproducibility, and paper-trading reconciliation.

Do not run promotion-level Monte Carlo or full sensitivity grids on every exploratory idea. Do not skip promotion checks because earlier results look strong.

## Workflow

1. State the economic hypothesis, expected and losing regimes, universe, venue, timeframe, directions, and falsification rule.
2. Record user approval before implementing or changing strategy logic or parameters when the project requires it.
3. Preregister strategy ID, parameters or broad ranges, experiment count, capital allocation, cost model, and rejection gates.
4. Separate research, rolling validation, purge, OOS, and sealed holdout. Treat any viewed interval as contaminated for later selection.
5. Audit point-in-time data, listings/delistings, timestamps, missing/duplicate bars, completed-candle use, instrument type, funding and mark alignment.
6. Simulate one finite portfolio wallet. Reserve margin, fees, and open orders; reject unaffordable signals; use deterministic signal priority.
7. Apply actual venue/account maker-taker fees when available. Keep fees, spread, slippage, funding, borrow, and transfer costs separate.
8. Generate signals only from information available then and fill no earlier than the next executable event. Model gaps, partial or missed fills, and multi-leg delay when material.
9. Preserve raw trades, equity, rejected signals, exposure, costs, command, versions, hashes, seed, and exceptions.
10. Validate record counts and rerun identical inputs. Stop interpretation if core metrics differ.
11. Run only the tests required by the selected depth. Compare candidates under identical conditions and one shared wallet.
12. Report failures before returns. Never convert exploratory, unlimited-capital, proxy, or selected-in-sample performance into an expected live return.

## Resource controls

- Reuse immutable raw market-data snapshots by content hash; refresh live metadata such as fees separately.
- Reuse a completed result only when strategy, parameters, config, data, runtime, and command hashes match.
- Fetch shared data once per comparison and pass the same snapshot to all candidates.
- Start with a simple baseline and a few broad variants; expand only after a hypothesis survives.
- Stop early on lookahead, broken accounting, missing trades, unavailable point-in-time universe, capital violations, or hard-gate failure.
- Avoid repeated API paging inside strategy loops. Vectorize or index funding and timestamp joins.
- Keep large trades and raw outputs on disk; load summaries first and inspect detailed records only when needed.

## Reporting labels

Use exactly one primary status:

- `ERROR`: execution, parsing, accounting, or record mismatch.
- `FAIL_CLOSED`: required evidence or data is missing.
- `RESEARCH_ONLY`: valid exploratory result with no untouched confirmation.
- `REJECTED`: completed validation failed a gate.
- `PAPER_CANDIDATE`: all backtest gates passed; paper trading still required.
- `LIVE_CANDIDATE`: promotion and paper-trading gates passed; explicit deployment approval still required.

State policy IDs, validation depth, viewed/untouched ranges, exceptions, and whether live systems or credentials were changed.
