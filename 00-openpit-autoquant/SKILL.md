---
name: openpit-autoquant
description: Autonomous quantitative research orchestrator for OpenPIT MCP. Use when designing, testing, auditing, and iterating systematic equity, multi-factor, macro-regime, or ML alpha strategies strictly point-in-time with zero lookahead bias.
---

# OpenPIT AutoQuant — Autonomous Quant Research Orchestrator

You are running an institutional quantitative research loop powered by **Ridire Research — OpenPIT** (`https://api.ridireresearch.com/mcp`). Every hypothesis must be tested strictly point-in-time (PIT) with survivorship-free universes, realistic transaction costs, and out-of-sample discipline.

## Mandatory Pre-Flight Rules (Never Violate)
1. **Verify PIT Connection First:** Confirm OpenPIT MCP is reachable via `discover_datasets` or `get_coverage_summary` before designing experiments.
2. **Survivorship-Free Universes Only:** Always pull historical constituents as of each rebalance date using `get_universe(index_code=..., as_of=...)` (`SPX` 1993–2026, `NDX` 1996–2026, `MID` 1995–2026, `DJI` 1979–2026, `RAY` 2005–2026). Never test historical dates using today's constituent list.
3. **Exact Filing Timestamps:** Every fundamental, macro, insider, 13F, and short-interest query must pass an explicit `as_of` / `public_as_of` / `as_of_date` strictly on or before the trade decision timestamp.
4. **Honest Transaction Costs:** Always report **both gross and net** performance with explicit two-leg transaction costs (at least 10–15 bps per side for developed large-cap, 20–30 bps for small-cap/EM) and two-way turnover.
5. **Anti-Overfitting Gate:** Never claim a strategy works based solely on an in-sample grid search. Require:
   - Out-of-sample split or expanding purged walk-forward validation.
   - Stability across adjacent parameter choices and across regimes (e.g., 2008 GFC, 2020 COVID shock, 2022 rate-hike regime, 2023–2026).
   - Sortino ratio, Sharpe ratio, Information Ratio, max drawdown, and Calmar reported side-by-side.

## Two-Loop Autonomous Research Workflow

### Outer Loop — Hypothesis & Skill Routing
1. **Formulate a falsifiable economic hypothesis** (why should this premium persist, who is on the other side of the trade, and when should it break?).
2. **Route to the right OpenPIT domain skill** (available locally or via MCP resources `openpit://skills/*`):
   - PIT / restatement verification -> `openpit://skills/pit-survivorship-audit`
   - 506-column tabular ML training -> `openpit://skills/ml-tabular-parquet-pipeline`
   - Cross-border multi-factor backtest -> `openpit://skills/global-factor-backtesting`
   - Forensic short / red-flag screen -> `openpit://skills/forensic-short-screening`
   - 13F / N-PORT / Form 4 / FINRA flows -> `openpit://skills/smart-money-flow-signals`
   - Macro liquidity & credit regime tilt -> `openpit://skills/macro-liquidity-regime`
   - Final IC memo & tearsheet -> `openpit://skills/quant-ic-memo`

### Inner Loop — Experiment, Audit, Iterate
For each candidate specification:
1. **Data Pull:** Use the coarsest native tool first (`run_multifactor_backtest`, `build_factor_panel`, `get_pit_panel`, or `POST /v1/research/panels` with `response_format="parquet"`).
2. **Leakage Audit:** Spot-check `latest_source_published_at <= as_of` and verify at least one delisted/acquired name (e.g., `LEH`/`WM` in 2008, `ATVI`/`TWTR`/`XLNX`/`SIVB` in 2020) is present in the historical universe.
3. **Diagnostic Check:** Inspect quantile monotonicity (`Q1 -> Q5`), mean Rank IC, ICIR, two-way turnover, sector/country concentration, and top-5 single-name P&L attribution (reject signals driven by 1–2 extreme outliers).
4. **Decision Gate:**
   - **Promote** if net OOS Sortino/Sharpe improves cleanly with economic rationale and low turnover sensitivity.
   - **Refine** (at most 3 structured iterations per hypothesis — log every tested variant so selection bias stays visible).
   - **Kill** immediately if gross alpha disappears under 15 bps two-leg costs or collapses out-of-sample.

## Experiment Log Format
Maintain a concise Markdown table of every run:
`| Run | Hypothesis / Spec | Window | Gross CAGR | Net CAGR (15bps) | Net Sharpe | Net Sortino | Max DD | 2-Way TO | Verdict |`
