---
name: global-factor-backtesting
description: Run country-neutral and sector-neutral multi-factor equity backtests across US, Canada, Europe, and APAC/EM using OpenPIT MCP with exact two-leg transaction costs, turnover, and Information Ratio.
---

# Global Multi-Factor Backtesting Playbook

Use this skill for cross-border factor research across `GLOBAL`, `USA`, `CANADA`, `EUROPE`, and `APAC_EM` using `run_multifactor_backtest` and `run_global_pit_backtest`.

## Step 1 — Run a Country-Neutral Composite Backtest
Call `run_multifactor_backtest` with explicit weights, neutralization, and realistic bps costs:

```json
{
  "tool": "run_multifactor_backtest",
  "arguments": {
    "region": "EUROPE",
    "factor_weights": {"earnings_yield": 0.5, "roe": 0.5},
    "neutralize_by": "country",
    "quantiles": 5,
    "rebalance_freq": "quarterly",
    "weighting": "equal",
    "transaction_cost_bps": 15,
    "min_market_cap_usd": 1000000000,
    "convert_to_usd": true,
    "start_date": "2021-01-01",
    "end_date": "2025-12-31",
    "max_universe": 400
  }
}
```

## Step 2 — Check Coverage & Methodology Notes
- **Actual Evaluated Window:** Always inspect `periods_evaluated` and `periods[0].start .. periods[-1].end`. Non-US `global_pit_fundamentals` statements populate primarily from Q1 2023 onward, while US SEC fundamentals span 2005–2026 (with pre-XBRL archive back to 1991) and price/momentum factors (`run_global_pit_backtest`) reach further back.
- **Two-Leg Transaction Costs:** OpenPIT deducts transaction costs on **both** the long leg (`Q_top`) and the short leg (`Q1`):
  `ls_net = (gross_Q5 - gross_Q1) - 2 * (one_way_to_Q5 + one_way_to_Q1) * cost_rate`.
- **Currency Consistency:** Keep `convert_to_usd=true` for cross-border portfolios (converts via 41 PIT daily FX pairs) so multi-country returns share a single numeraire.

## Step 3 — Mandatory Diagnostics to Report
Always report a structured side-by-side table containing:
1. Evaluated period range & average `scored_stocks` per rebalance.
2. **Q5 Long-Only Net:** CAGR, Sharpe, Max Drawdown, and **Information Ratio** vs. regional benchmark (`^STOXX50E`, `EEM`, `^GSPC`).
3. **Q5 − Q1 Long-Short:** Gross CAGR/Sharpe vs. **Net CAGR/Sharpe** (explicitly showing annual bps drag).
4. **Turnover:** `avg_two_way_turnover_q_top` and `avg_two_way_turnover_long_short`.
5. **Signal Quality:** `mean_rank_ic`, `icir`, and full `Q1 -> Q5` monotonicity ladder.
6. **Sensitivity Check:** Re-run with `weighting="cap"` and `transaction_cost_bps=25` to verify the alpha isn't trapped in illiquid smaller names.

## Step 4 — Downstream Backtesting Traps & Executable Audit Gate
If exporting OpenPIT signals into custom Python backtesters (`vectorbt`, `alphalens-reloaded`, `empyrical`, `quantstats`, `pandas`):
- **Execution lag trap:** Never fill trades at the same bar's close used to compute the signal (`vectorbt` default); always lag executions to `T+1` and test sensitivity with `shifted_returns`.
- **Cross-entity groupby trap:** Always `.sort_values(['symbol', 'as_of_date']).groupby('symbol')` before rolling/shift/ffill on multi-country stacked panels.
- **Risk-free scaling trap:** Convert annualized `rf` to per-period (`rf / periods_per_year`) before computing daily/monthly Sharpe or Sortino.
- **Executable audit gate:** Pass your strategy returns, two-way turnover, per-entity P&L, and shifted returns to `run_backtest(operation="audit_strategy")` (or local `openpit.client.audit.check(...)`) to verify `cost_curve` (break-even bps), `stress_concentration` (ex-top-5 P&L), `stress_rebalance_shift`, and `check_rf_scale` return `VERDICT: PROMOTE`.
