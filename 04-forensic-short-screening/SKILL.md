---
name: forensic-short-screening
description: Run point-in-time forensic accounting and short-candidate screens combining Beneish M-Score, Sloan accruals, serial SEC restatements, 10-K Risk-Factor YoY diffs ("Lazy Prices"), debt maturity walls, and 10b5-1-filtered insider selling.
---

# Forensic Accounting & Short-Screening Playbook

Use this skill to screen for earnings manipulation, deteriorating accounting quality, stealth risk-factor expansion, and refinancing stress strictly point-in-time (`<= as_of_date`).

## Multi-Signal Forensic Stack (OpenPIT MCP Tools)
1. **Accounting Quality & Earnings Manipulation:**
   - Pull `build_factor_panel` (or `get_pit_panel` with `metric_preset="quality_forensics"`) to inspect:
     - `factor.sloan_accruals` = `(Net Income - Operating Cash Flow) / Total Assets` (high positive accruals > `+10%` flag paper earnings unsupported by cash).
     - `factor.altman_z_score` (`< 1.81` distress zone for non-financials).
     - `factor.piotroski_f_score` (`<= 3` deteriorating fundamentals).
     - `derived.beneish_m_score` (`> -1.78` classic earnings manipulation flag).
2. **Serial Restatements & Item 4.02 Non-Reliance:**
   - Call `get_corporate_events(ciks=..., categories=["restatement_non_reliance"], as_of=...)` and `get_fundamentals` restatement vintages to detect repeated downward revisions to prior periods.
3. **"Lazy Prices" YoY 10-K Risk Factor / MD&A Diff:**
   - Call `diff_sec_filing_sections` strictly `<= as_of_date` to measure Jaccard/cosine similarity drop and newly added litigation, liquidity, going-concern, or customer-concentration language vs. the prior year's 10-K.
4. **Debt Refinancing Wall & Coverage:**
   - Call `get_debt_structure(cik=..., as_of_date=...)` to inspect Y1–Y5 maturity cliffs, net debt / EBITDA, and interest coverage.
5. **10b5-1-Filtered C-Suite Insider Selling:**
   - Call `get_insider_signals(ciks=..., as_of_date=..., window_days=90)` to isolate **discretionary** officer/director sales rather than pre-scheduled 10b5-1 sales.

## Short-Squeeze Risk Guardrail (Always Check Before Shorting!)
Before recommending any short candidate, pull:
- `flow.finra_short_interest_pct` & `flow.finra_days_to_cover` (`> 15%` SI or `> 8` DTC flags crowded squeeze risk).
- `get_hf_crowding_signals` & `flow.nport_short_to_long` to check institutional crowding.

## Output Format
Rank top candidates in a right-aligned table showing Ticker, Sector, Sloan Accruals, Piotroski F, Altman Z, Restatement/10-K Diff Flags, Discretionary Insider Activity, Short Interest %, and Days to Cover.
