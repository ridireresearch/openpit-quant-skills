---
name: peer-comps-valuation
description: Build institutional public trading comps tables, historical point-in-time valuation bands, segment revenue/margin breakdowns, and executive pay-for-performance governance audits across US and global peers.
---

# Institutional Peer Comps, Valuation Bands & Governance Playbook

Use this skill to construct an instant, audit-ready public trading comps sheet and historical PIT valuation range for any US or global company strictly as of `as_of_date`.

## Core OpenPIT MCP Tool Sequence
1. **Peer Group Discovery & Comps Matrix:**
   - Call `get_peer_comps` and `compare_companies_pit` (with `as_of_date`) to assemble GICS/SIC peers on identical point-in-time TTM metrics: Market Cap, Enterprise Value, EV/Revenue, EV/EBITDA, P/E, FCF Yield, Gross Margin, Operating Margin, ROIC, and Net Debt/EBITDA.
   - For international peers, use `get_global_fundamentals` and `get_global_fx_rate` so all peer multiples normalize cleanly into a single reporting currency.
2. **Growth & Segment Quality Decomposition:**
   - Call `get_growth_metrics` and `get_financial_statements` to compare 1Y/3Y revenue CAGR, EPS growth, Rule of 40 (for software/tech), and incremental operating margins.
   - Call `get_segments` to break down revenue and operating income by business line and geography, highlighting higher-multiple growth engines vs. legacy drags.
3. **Historical PIT Valuation Band:**
   - Pull `get_pit_panel` across quarterly `as_of_dates` over the prior 5-10 years for the target issuer to compute its own historical median, 25th, and 75th percentile EV/EBITDA, P/E, and FCF Yield without restatement bias.
4. **Governance & Pay-for-Performance Audit:**
   - Call `get_exec_compensation` alongside `get_insider_signals` to verify CEO/NEO total compensation vs. 3-year total shareholder return, stock-based compensation dilution, and insider skin in the game.

## Verification Guardrails
- Confirm all peer TTM multiples share the exact same `as_of_date` and FX basis.
- Note any negative-EBITDA or negative-earnings peers as `NM` rather than distorting peer group medians.

## Output Format
Deliver: (1) Right-aligned Peer Trading Comps Table with Peer Median & Target Premium/Discount %, (2) Historical 5Y/10Y PIT Multiple Band summary, (3) Segment Mix table, and (4) Concise Governance & SBC Dilution note.
