# Codex Trading Skills

Reusable Codex skills for validating algorithmic-trading research without sharing exchange credentials or project data.

## Included skill

### `validate-trading-backtest`

Applies fail-closed checks to strategy design, backtests, optimization, walk-forward validation, paper trading, and live-promotion decisions.

It covers:

- lookahead and survivorship bias;
- finite shared capital and exposure;
- fees, slippage, funding, and execution delay;
- research/OOS/holdout separation;
- parameter sensitivity and concentration;
- reproducibility and promotion gates.

Project-specific `AGENTS.md` and policy files take precedence over the bundled fallback policy.

## Install with Codex

Ask Codex:

```text
$skill-installer https://github.com/sloper-1/codex-trading-skills/tree/main/skills/validate-trading-backtest 에서 스킬 설치해줘.
```

Then start a new Codex task and use:

```text
$validate-trading-backtest Validate this strategy backtest before paper trading.
```

The skill may also trigger automatically for backtesting, Hyperopt, walk-forward, strategy comparison, paper-trading, and live-promotion requests.

## Manual installation

Copy `skills/validate-trading-backtest` to:

- Windows: `%USERPROFILE%\.codex\skills\validate-trading-backtest`
- macOS/Linux: `~/.codex/skills/validate-trading-backtest`

Restart Codex or open a new task if the skill list is cached.

## Security

This repository contains no exchange keys, account identifiers, trading positions, `.env` files, or backtest datasets. The skill instructs Codex to read venue credentials only through the active project's approved secret mechanism and never bundle them into reports or manifests.

## License

MIT
