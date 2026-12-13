---
name: quant-ic-memo
description: Synthesize OpenPIT MCP fundamentals, valuation comps, debt maturity walls, smart-money flows, and backtest diagnostics into a crisp, institutional Investment Committee (IC) memo or single-name PIT tearsheet.
---

# Institutional IC Memo & Single-Name PIT Tearsheet Playbook

Use this skill when turning raw OpenPIT MCP outputs into an executive-ready Investment Committee (IC) memo, single-name research brief, or strategy audit report.

## Single-Name Tearsheet Tool Sequence (All Strictly `<= as_of_date`)
1. **Identity & Sector:** `resolve_entity` / `get_issuer_metadata` (CIK, CUSIP, official GICS sector & industry group).
2. **Multi-Period Financials:** `get_financial_statements(cik=..., as_of_date=...)` or `get_xbrl_tearsheet(cik=..., as_of_date=...)`.
3. **Peer Relative Valuation:** `get_peer_comps(ticker=..., as_of_date=...)` (GICS peer percentile ranks on P/E, EV/EBITDA, FCF yield, ROE, GP/A, buyback & shareholder yield).
4. **Balance Sheet & Debt Wall:** `get_debt_structure(cik=..., as_of_date=...)`.
5. **Ownership & Smart Money:** `get_13f_top_holders`, `get_insider_signals`, `get_short_interest`, `get_dark_pool_activity`.
6. **Catalysts & Red Flags:** `get_corporate_events`, `diff_sec_filing_sections`, `get_earnings_surprises`.

## Institutional Formatting Standards
- **Lead with the Verdict:** Open with a 3-sentence executive thesis (Long / Short / Pass, key valuation & quality anchors, primary catalyst, and primary risk).
- **Right-Align All Numeric Columns:** Always right-align prices, multiples, yields, dollar figures, Z-scores, and percentages in Markdown tables.
- **Explicit PIT Provenance Footer:** Always state the exact `as_of` UTC cutoff timestamp, the latest SEC accession number / filing timestamp observed, and confirm zero post-cutoff data was used.
- **Balanced Risk Section:** Include a dedicated bear case / thesis-kill section quantifying downside sensitivity (leverage, accruals, crowding, short-squeeze risk, or macro regime vulnerability).
