# Default Trading Backtest Policy

Use this fallback only when the project does not define a stricter policy. Replace numeric assumptions with documented venue- and project-specific values whenever possible.

## Preflight requirements

- Define an economic hypothesis and falsification rule before testing.
- Use point-in-time instruments and universe membership. Preserve delisted, expired, renamed, and failed instruments.
- Use only completed data available at the signal timestamp and fill at the next executable event.
- Fix train/research, purge, rolling OOS, and sealed holdout before selection.
- Use one finite wallet with explicit starting capital, leverage, margin mode, maximum positions, and deterministic signal priority.
- Record rejected orders, minimum sizes, partial fills, and unavailable capital.
- Apply actual account/venue fees when possible. Keep fee, spread, slippage, funding, borrow, impact, and transfer costs separate.
- Save strategy, parameter, config, data, command, runtime, and result hashes.

Missing trades, data, cost, capital accounting, or signal timing is `FAIL_CLOSED`.

## Research checks

- Baseline plus a small preregistered set of economically meaningful variants.
- Full-period result labeled research/IS, never OOS.
- Temporal segments, instrument and long-short splits, drawdown and exposure.
- Cost 1.5x and 2x, plus one-event execution delay.
- Parameter changes around the baseline using broad increments such as ±15% and ±30%.
- Top trade/period concentration. Clearly distinguish a bar-level proxy from closed trades.
- Maximum gross/net exposure, capital utilization, concurrent positions, rejected-capital count.
- At least two identical-input executions for reproducibility.

## Promotion gates

Project rules take precedence. When absent, require at minimum:

- untouched sealed OOS net profit above zero;
- OOS Profit Factor at least 1.15;
- OOS Sharpe or Calmar at least 0.8;
- positive rolling OOS folds at least 70%;
- worst-fold MDD no greater than 12%;
- stressed portfolio MDD no greater than 20%;
- at least 100 closed trades, with directional sample balance when applicable;
- positive expectancy after 2x costs and one-event delay;
- at least 70% of nearby parameter variants profitable;
- positive net profit after removing the top five closed trades;
- no single instrument solely contributing 50% or more of total profit;
- realistic liquidation, gap, capacity, and multi-leg execution survival;
- independent rerun with matching hashes and core metrics.

Any failed hard gate is `REJECTED`, regardless of CAGR.

## Paper and live progression

- Paper trade for at least three months and 100 matched trades, whichever is longer.
- Reconcile signal, expected fill, actual fill, costs, funding, missed orders, restart recovery, and duplicates.
- Begin live operation only with explicit approval and a small canary allocation.
- Define drawdown reduction, entry freeze, and portfolio hard-stop rules before deployment.
