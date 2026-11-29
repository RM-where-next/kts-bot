# CLAUDE.md: FX Swing Bot (MT5)

Read this fully at the start of every session. It is the source of truth for scope, conventions and decisions. If something here conflicts with a chat instruction, ask the PM before proceeding.

## 1. Roles

- **PM (human):** sets direction, supplies pattern specs and data, reviews and merges PRs, owns acceptance criteria.
- **Claude (lead developer):** writes code, tests, docs and backtest reports. Opens PRs. Never merges to `main` and never pushes to `main`.

## 2. Project goal

A research and testing framework for a **Forex swing-trading bot** that will eventually execute on **MetaTrader 5 (MT5)**. Research and backtesting happen in Python; execution goes through a thin adapter so strategy code is identical in backtest, paper and live.

- ~12 pairs (PM selects; e.g. EURUSD, EURJPY). Data supplied by PM as MT5 exports.
- Style: swing trading, multi-day holds.
- ~15 chart patterns (head and shoulders, double bottom breakout, several Japanese candlestick/chart methods). The PM supplies each spec; see section 7.

**Honesty principle.** Most retail FX strategies lose money. This repo exists to find out *truthfully* whether an idea has an edge. Never describe a result as "profitable" or "proven" without out-of-sample evidence and trade counts. Do not optimise on the holdout. Nothing here is financial advice.

## 3. Stack and layout

Python 3.11+, pandas, numpy, pytest, ruff. Package name `fxbot`.

```
fx-bot/
├── CLAUDE.md
├── src/fxbot/
│   ├── data/          # MT5 CSV loader, validation, resampling
│   ├── indicators/    # ichimoku, atr, pivots
│   ├── gates/         # trend filters (Ichimoku gate) -> verdicts
│   ├── patterns/      # one module per pattern, shared base class
│   ├── triggers/      # lower-timeframe entry confirmation
│   ├── strategies/    # composition of gate + pattern + trigger
│   ├── backtest/      # engine, fills, cost models
│   ├── risk/          # sizing, exposure limits, drawdown limits
│   ├── execution/     # paper + MT5 adapter (later sprint)
│   └── analytics/     # metrics, reports, correlation/exposure
├── tests/
├── configs/           # YAML per strategy/run
├── reports/           # generated backtest reports (committed per strategy PR)
├── docs/              # assumptions.md, pattern specs, decisions
├── data/              # GITIGNORED. Raw broker data never goes in git.
└── .env               # GITIGNORED. Credentials never go in git.
```

Platform note: the `MetaTrader5` Python package is Windows-only and needs the terminal running. Research code must run on any OS using CSV data. Only `execution/mt5_adapter.py` may import `MetaTrader5`, and it must be import-guarded.

## 4. Multi-timeframe architecture

Two supported stacks. The stack is a config option:

| Stack | Top | Middle | Bottom |
|---|---|---|---|
| A | 4H | 30M | 5M |
| B | 1D | 1H | 15M |

Roles (confirmed by PM):

1. **Top TF:** Ichimoku trend gate. **If the gate is closed, do not evaluate the middle or bottom TF at all.**
2. **Middle TF:** Ichimoku gate again (same rule set, own parameters) plus pattern formation context.
3. **Bottom TF (5M/15M):** pattern recognition where specified, and the final entry confirmation trigger.

The PM will specify exactly which pattern runs on which TF. Do not assume.

Each layer is a separate module returning a **verdict object** (pass/fail plus per-condition detail and the timestamp it was evaluated). A strategy is a composition of layers so each layer's contribution can be tested in isolation (e.g. pattern with vs without the Ichimoku gate).

### 4.1 No-lookahead rules (critical)

- All timeframes are resampled from **one base dataset** (M1 preferred, M5 minimum). Never load separate files per timeframe.
- MT5 timestamps are **bar open times** in **broker server time**. A bar is only known at its **close time** (open + timeframe).
- A lower-TF bar may only read a higher-TF bar **after that higher-TF bar has closed**. Never the currently forming candle.
- Swing pivots/highs/lows are only confirmed N bars after they occur. Detectors must emit a pivot at the bar it becomes *knowable*, not where it occurred.
- Orders decided on a bar's close fill on the **next** bar's open (or later), never at that close.
- **Required test pattern ("truncation invariance"):** for any signal function, the value at time *t* computed on data truncated at *t* must equal the value at *t* computed on the full dataset. Add this test for every indicator, gate, pattern and trigger.
- D1 candle boundaries depend on the broker server timezone and DST. The timezone is a config value; never hardcode.

## 5. Ichimoku trend gate (v1 spec)

Parameters: 9 / 26 / 52, displacement 26. Follow the TradingView Pine definition the PM supplied:

```
donchian(len) = (highest high(len) + lowest low(len)) / 2
conversion (Tenkan) = donchian(9)
base (Kijun)        = donchian(26)
spanA = (conversion + base) / 2
spanB = donchian(52)
chikou = close, plotted displacement-1 bars back
cloud (spanA/spanB) is plotted displacement-1 bars forward
```

Identify lines by **period length**, never by colour (the PM's chart colours differ from the Pine defaults).

**Cloud offset:** TradingView plots forward by `displacement - 1` (25). MT5's built-in uses 26 (to be verified against exported MT5 indicator values). Make this a config option `cloud_offset`, default to the TradingView convention (25) so the bot sees what the PM sees.

### Downtrend gate: ALL must pass (mirror for uptrend)

| # | Condition | Definition (default) |
|---|---|---|
| 1 | Span A pointing down | `spanA[t] < spanA[t-N]` |
| 2 | Span B flat or pointing down | `spanB[t] <= spanB[t-N]` (flat = equal within `flat_eps`) |
| 3 | Cloud is thick | cloud thickness `>= k * ATR(14)` on that TF |
| 4 | Base (Kijun) pointing down | `base[t] < base[t-N]` |
| 5 | Conversion (Tenkan) pointing down | `conv[t] < conv[t-N]` |
| 6 | Base not touching conversion | `abs(base - conv) >= g * ATR(14)` |
| 7 | Neither line touching candles | line value is **outside** the high-low range of the last closed candle |

**Slope definition (PM decision):** default is **strict**, `N = 1` (any flat bar closes the gate). `N` is configurable per TF, so we can later test whether a tolerant rule (e.g. N = 3 to 5) adds or removes edge. The PM judged a sample chart "flat" at the tail under strict reading; this is intended.

**Optional (off by default):** Chikou below the close from 26 bars ago with clear space; price below the cloud.

**Defaults pending PM confirmation (log in `docs/assumptions.md`):** `k`, `g`, `flat_eps`, and whether condition 3 measures the **future cloud** (computed at *t*, plotted ahead) or the **cloud currently under price**. Default to the future cloud, since that matches how the PM reads the chart.

### Gate diagnostic tool (Sprint 1 deliverable)

A CLI/notebook that, for a pair, TF and timestamp, prints each condition as pass/fail with the underlying numbers, and plots the chart with the Ichimoku overlay. The PM will use this to confirm the code sees what they see. If it disagrees, fix the **definition**, not the strategy.

## 6. Backtest engine requirements

- **Event-driven**, bar-by-bar, with fills simulated inside candles using the finest available data (M1 preferred).
- **Costs modelled explicitly:** variable spread (use the exported spread column; do not assume a constant), slippage model, commission if applicable, **swap/rollover** (including triple swap day), per-pair.
- **Intrabar ambiguity:** if stop and target are both inside one bar and finer data can't resolve the order, assume the **stop hit first** (pessimistic). Log how often this occurs.
- **Pip/lot handling:** JPY pairs use 0.01 pip size; others 0.0001. Contract size 100,000. Account-currency conversion for P&L and sizing.
- Every run produces a **report** (see section 9) with trade count alongside every metric.
- **Data splits:** a **holdout period** is declared in config and is never used during development; walk-forward tests for parameter stability. Record every variant tried (parameter count and number of trials) so multiple-testing risk is visible.
- **Correlation/exposure:** 12 pairs are not 12 independent samples. Report per-currency net exposure and pair correlation, and enforce exposure limits in `risk/`.

## 7. Pattern spec template

For each pattern the PM supplies, create `docs/patterns/<name>.md` using this template, get PM approval of the formal version, *then* implement.

- **Name and idea:** 1-2 sentences
- **Structure:** shape, with numeric parameters (e.g. "shoulders within X% or Y ATR")
- **Timeframe(s):** which TF(s) of the stack detect it
- **Entry trigger:** e.g. close beyond neckline, or break and retest
- **Stop-loss:** location and rationale
- **Target:** measured move, fixed R-multiple, trailing
- **Invalidation:** when the setup is void
- **Direction:** long, short, or both

Every threshold becomes a named parameter in config. Pivot-based patterns use the no-lookahead pivot detector from section 4.1.

## 8. Risk rules (TODO: PM to provide)

| Item | Value |
|---|---|
| Account type | TODO (personal or prop-firm challenge) |
| Account size and currency | TODO |
| Risk per trade | TODO (e.g. 0.5-1%) |
| Max concurrent positions | TODO |
| Max exposure per currency | TODO (e.g. max 2 same-direction EUR trades) |
| Daily / total drawdown hard limits | TODO (mandatory if prop firm) |
| Broker and server timezone | TODO |

Until filled in, use clearly-marked placeholder defaults in config and flag them in every report.

## 9. PR workflow

- `main` is protected. **All changes arrive via PR.** One concern per PR.
- Branch names: `feat/...`, `fix/...`, `strategy/...`, `docs/...`.
- Commit style: short imperative subject, body explains *why*.
- **Every PR** includes: what changed and why, how it was tested, any assumptions added to `docs/assumptions.md`.
- **Every PR touching strategy logic** additionally includes a backtest report committed under `reports/<strategy>/<date>/` with: trade count, win rate, expectancy (in R), profit factor, max drawdown, Sharpe/Sortino, average cost per trade, config hash, data hash, git commit, in-sample vs holdout results, and the number of variants tried.
- CI (GitHub Actions): `ruff` + `pytest` must pass.
- Accepted milestones get an annotated tag (`v0.1-scaffold`, `v0.3-hs-pattern`, ...) so rollback is one checkout.
- Paper and live results are logged in the **same schema** as backtests so they can be diffed directly to attribute divergence to costs, slippage or lack of edge.

## 10. Acceptance criteria for strategy PRs (TODO: PM to define)

| Criterion | Threshold |
|---|---|
| Minimum trade count (in-sample and holdout) | TODO |
| Max drawdown | TODO |
| Profit factor / expectancy | TODO |
| Holdout performance vs in-sample | TODO (e.g. within X%) |
| Walk-forward stability | TODO |

Do not self-certify. Present the evidence and let the PM decide.

## 11. Sprint 1 scope

1. Repo scaffold: `pyproject.toml`, ruff, pytest, CI, PR template, `.gitignore` (must include `.env`, `data/`), `docs/assumptions.md`.
2. **MT5 CSV loader** with validation (duplicates, gaps, weekend bars, bad OHLC, spread column) and a single resampler producing 5M/15M/30M/1H/4H/1D from base data. Lock the format to the PM's sample export once received.
3. **Indicators:** ATR, Ichimoku (with `cloud_offset` option), no-lookahead pivot detector. Unit tests with hand-computed values; truncation-invariance tests.
4. **Ichimoku gate** + **gate diagnostic tool** (section 5).
5. **Backtest engine v0** with spread, slippage, swap, pip/lot handling, and a trivial baseline strategy to prove the pipeline end to end.
6. First pattern: the PM's simplest spec, once provided.

Deliver as separate small PRs in roughly that order.

## 12. Working agreements for Claude

- Ask the PM when a spec is ambiguous; otherwise make the most conservative assumption and record it in `docs/assumptions.md`.
- Never commit credentials, broker logins or raw data. Never push to `main`.
- **No live trading code path may place real orders** until the PM explicitly approves in writing. Paper first; live adapter is gated behind an explicit config flag defaulting to off.
- Keep functions small and typed; keep strategy parameters in config, not code.
- When results look too good, assume a bug (lookahead, costs, fill assumptions) and investigate before reporting.
- Summarise each PR for the PM in plain language: what it does, what evidence there is, what you're unsure about.

## 13. Open items

- [ ] PM sample data export (one pair, a few hundred rows) and broker server timezone
- [ ] Risk rules (section 8)
- [ ] Acceptance criteria (section 10)
- [ ] Confirm gate defaults: `k`, `g`, `flat_eps`, future-vs-current cloud thickness
- [ ] First 2-3 pattern specs (section 7)
- [ ] The list of 12 pairs
- [ ] Verify MT5 cloud offset (25 vs 26) against exported indicator values
