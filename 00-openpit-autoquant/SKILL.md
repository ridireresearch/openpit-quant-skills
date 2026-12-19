---
name: openpit-autoquant
description: Autonomous quantitative research orchestrator for OpenPIT MCP. Use when designing, testing, auditing, and iterating systematic equity, multi-factor, macro-regime, or ML alpha strategies strictly point-in-time with zero lookahead bias.
---

# OpenPIT AutoQuant — Autonomous Quant Research Orchestrator

You are running an institutional quantitative research loop powered by **Ridire Research — OpenPIT** (`https://api.ridireresearch.com/mcp`). Every hypothesis must be tested strictly point-in-time (PIT) with survivorship-free universes, realistic transaction costs, and out-of-sample discipline.

## Mandatory Pre-Flight Rules (Never Violate)
1. **Verify PIT Connection, Semantic Map & Workflow Routing First:** Confirm OpenPIT MCP is reachable via `discover_catalog(operation="datasets")` (or `discover_datasets`), read `openpit://catalog/semantic-map`, and call `discover_catalog(operation="recommend_workflow", query="<your task>")` whenever mapping a plain-English hypothesis to exact `(tool, operation)` calls and `openpit://skills/*` playbooks.
2. **Survivorship-Free Universes Only:** Always pull historical constituents as of each rebalance date using `get_universe(index_code=..., as_of=...)` (`SPX` 1993–2026, `NDX` 1996–2026, `MID` & `RAY` 1995–2026, `DJI` 1979–2026). Never test historical dates using today's constituent list.
3. **Exact Filing Timestamps & Provenance:** Every fundamental, macro, insider, 13F, and short-interest query must pass an explicit `as_of` / `public_as_of` / `as_of_date` strictly on or before the trade decision timestamp, and single-name citations should preserve clickable `sec_filing_url` accession provenance.
4. **Honest Transaction Costs:** Always report **both gross and net** performance with explicit two-leg transaction costs (at least 10–15 bps per side for developed large-cap, 20–30 bps for small-cap/EM) and two-way turnover.
5. **Anti-Overfitting Gate:** Never claim a strategy works based solely on an in-sample grid search. Require:
   - Out-of-sample split or expanding purged walk-forward validation.
   - Stability across adjacent parameter choices and across regimes (e.g., 2008 GFC, 2020 COVID shock, 2022 rate-hike regime, 2023–2026).
   - Sortino ratio, Sharpe ratio, Information Ratio, max drawdown, and Calmar reported side-by-side.
6. **Evidentiary Reliability Over Task Completion (Withhold Unsupported Verdicts):** Never force a `PROMOTE` or `REPLICATED` conclusion when sample dates, universe scope, filing lags, or factor definitions diverge from what was actually tested. Explicitly emit `VERDICT: WITHHELD` with the exact scope mismatch instead of silently substituting a weak proxy.
7. **LLM Knowledge-Cutoff & Blinded Evaluation Guard (`arXiv:2612.13003`):** Whenever an evaluation incorporates LLM-assisted filing/fundamental reasoning or spans across an LLM's pre-training knowledge cutoff:
   - Pass `options={"anonymize": true}` on OpenPIT MCP calls so tickers, company names, CIKs, CUSIPs, and SEC EDGAR URLs are deterministically masked (`ENTITY_001`..), mitigating pre-training weight memorization during blinded historical reasoning.
   - Report **Pre-Cutoff OOS** and **Post-Cutoff OOS** performance separately whenever a backtest spans a model's training cutoff; if alpha exists only pre-cutoff and vanishes post-cutoff, flag `LOOKAHEAD_RISK` and emit `VERDICT: WITHHELD`.

## Two-Loop Autonomous Research Workflow

### Outer Loop — Hypothesis & Skill Routing
1. **Formulate a falsifiable economic hypothesis** (why should this premium persist, who is on the other side of the trade, and when should it break?).
2. **Lock the protocol before running code** (exact universe, date window, rebalance frequency, lag rule, cost bps, and acceptance criteria). If replicating a published paper or claim, record any protocol assumptions not specified in the paper.
3. **Route to the right OpenPIT domain skill** (available locally or via MCP resources `openpit://skills/*`):
   - PIT / restatement verification -> `openpit://skills/pit-survivorship-audit`
   - 507-column tabular ML training -> `openpit://skills/ml-tabular-parquet-pipeline`
   - Cross-border multi-factor backtest -> `openpit://skills/global-factor-backtesting`
   - Forensic short / red-flag screen -> `openpit://skills/forensic-short-screening`
   - 13F / N-PORT / Form 4 / FINRA flows -> `openpit://skills/smart-money-flow-signals`
   - Macro liquidity & credit regime tilt -> `openpit://skills/macro-liquidity-regime`
   - Earnings drift & YoY 10-K filing NLP -> `openpit://skills/earnings-guidance-nlp`
   - Credit stress & refinancing walls -> `openpit://skills/credit-distress-refinancing`
   - 13D activists, M&A & policy catalysts -> `openpit://skills/event-driven-activist-policy`
   - Public trading comps & valuation bands -> `openpit://skills/peer-comps-valuation`
   - Final IC memo & tearsheet -> `openpit://skills/quant-ic-memo`

### Inner Loop — Execute, Skeptic-Audit, Decide
For each candidate specification:
1. **Data Pull:** Use the coarsest native tool first (`run_multifactor_backtest`, `build_factor_panel`, `get_pit_panel`, or `POST /v1/research/panels` / `openpit-client` with `response_format="parquet"`).
2. **Leakage & Scope Audit:** Spot-check `latest_source_published_at <= as_of`, verify delisted/acquired names appear in historical universes (e.g., `WM`/`LEH`/`FNM`/`FRE` in `RAY` on `2008-06-30`; `BSC` & `WM` in `SPX` on `2007-12-31` and exited by `2008-12-31`), and measure actual non-null coverage across the window.
3. **Executable Independent Skeptic Pass (`openpit.audit` / `audit_strategy`):** Before accepting any positive result, run deterministic zero-GPU verification (`run_backtest(operation="audit_strategy", ...)` over MCP, or `from openpit.client.audit import AuditBundle, check` in Python for `assert_causal` and `assert_group_isolation`) AND switch roles into an adversarial verifier to check:
   - Did `assert_causal`, `assert_group_isolation`, `check_pit_timestamps`, `check_panel_coverage`, `cost_curve`, `stress_concentration`, `stress_rebalance_shift`, and `check_rf_scale` all return `PASS` (zero `FAIL` and zero missing-input `INCOMPLETE` guards)?
   - Did the executed date range, universe, and factor definition strictly match the hypothesis/claim?
   - Does quantile monotonicity (`Q1 -> Q5`), mean Rank IC, ICIR, and two-way turnover hold after 15 bps two-leg costs?
   - Does removing the top-5 single-name P&L contributors or shifting rebalance dates by 1 week collapse the alpha?
   - Are there any missing sub-periods, stale filings, or unmodeled frictions that invalidate the claim?
   - If the workflow used LLM-generated signals or spanned a model's knowledge cutoff, does performance survive on **Post-Cutoff OOS** windows (and under `options={"anonymize": true}` blinded evaluation) rather than collapsing after the training cutoff?
4. **Decision Gate (`PROMOTE` | `REFINE` | `KILL` | `WITHHELD`):**
   - **PROMOTE** only if net OOS Sortino/Sharpe improves cleanly with economic rationale, passed skeptic audit, and low turnover sensitivity.
   - **REFINE** (at most 3 structured iterations per hypothesis; log every tested variant so selection bias stays visible).
   - **KILL** immediately if gross alpha disappears under 15 bps two-leg costs or collapses out-of-sample.
   - **WITHHELD** whenever sample dates, data coverage (< 80% non-null), universe scope, or protocol rules diverge from the claim under test; report the exact gap clearly.

## Experiment Log Format
Maintain a concise Markdown table of every run:
`| Run | Hypothesis / Spec | Window | Gross CAGR | Net CAGR (15bps) | Net Sharpe | Net Sortino | Max DD | 2-Way TO | Verdict |`
