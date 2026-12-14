---
name: credit-distress-refinancing
description: Screen leveraged corporate issuers for debt maturity walls, refinancing stress, weak interest coverage, and Altman Z / Beneish M distress signals conditioned on live point-in-time high-yield credit spreads.
---

# Credit Stress, Refinancing Wall & Solvency Playbook

Use this skill for credit-hedge, distressed-equity, and short-book balance-sheet screening strictly point-in-time (`<= as_of_date`).

## Core OpenPIT MCP Tool Sequence
1. **Macro Credit Backdrop (Rate & Spread Regime):**
   - Call `get_macro_regime` and `get_macro_vintages` for `DFF`, `DGS10`, `BAMLH0A0HYM2` (US HY OAS), `BAA10Y`, and `DRTSCILM` (bank C&I lending tightening) strictly `<= as_of_date`.
   - Establish the prevailing refinancing cost baseline before judging issuer leverage.
2. **Debt Maturity Walls & Structure:**
   - Call `get_refinancing_wall_risk` and `get_debt_structure` to map Y1-Y5 principal maturities, total debt, cash & equivalents, net debt / EBITDA, and floating-rate exposure.
   - Flag issuers with `> 30%` of total debt maturing within 24 months while cash + TTM FCF fails to cover near-term maturities.
3. **Solvency & Earnings-Quality Stress:**
   - Call `get_forensic_accounting_score` and `get_financial_statements` to verify EBIT / Interest Expense (`< 2.0x` stress), Altman Z-Score (`< 1.81` non-financial distress zone), Beneish M-Score (`> -1.78`), and negative operating cash flow streaks.
4. **Segment & Supply-Chain Concentration:**
   - Call `get_segments` and `get_supply_chain_exposure` to check whether debt service depends on a single declining business unit or concentrated customer base.
   - Cross-check `get_corporate_events` for covenant waivers, credit-facility amendments, auditor changes, or Item 4.02 non-reliance notices.

## Verification Guardrails
- Exclude Financials and REITs from standard Altman Z-Score and EV/EBITDA leverage thresholds; evaluate banks on CET1/capital adequacy and tangible book leverage instead.
- Use `accepted_at_utc <= as_of` so subsequent restructurings or bankruptcies never leak into historical credit screens.

## Output Format
Produce a right-aligned credit risk table: Ticker, Sector, Net Debt/EBITDA, Interest Coverage, 24M Maturity Wall (% Debt), Altman Z, HY OAS Regime, and Key Balance-Sheet Catalyst/Risk.
