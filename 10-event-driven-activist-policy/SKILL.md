---
name: event-driven-activist-policy
description: Run point-in-time event-driven and special-situations catalyst screens across Schedule 13D activist campaigns, M&A/spinoff pipelines, federal contract awards, clinical trial catalysts, and corporate lobbying signals.
---

# Event-Driven, Activist 13D & Policy-Catalyst Playbook

Use this skill to discover and backtest corporate catalysts across activist filings, M&A/spinoffs, federal procurement, biotech clinical pipelines, and Washington policy exposure strictly point-in-time (`<= as_of_date`).

## Core OpenPIT MCP Tool Sequence
1. **Activist Campaigns & Corporate Actions:**
   - Call `get_activist_13d` to identify fresh Schedule 13D filings (`>= 5%` active stakes), stake changes, and named activist investors strictly `<= as_of_date`.
   - Call `get_ma_and_ipo_events` and `get_corporate_events` to map live M&A bids, spinoffs, divestitures, and major 8-K strategic-review announcements.
2. **Government Procurement & Policy Catalysts:**
   - Call `get_federal_contracts` to measure trailing 12M US federal contract award momentum relative to issuer TTM revenue (high-signal for defense, aerospace, GovIT, and infrastructure equities).
   - Call `get_lobbying_and_policy_signals` to track quarterly lobbying spend surges and targeted legislative issue codes.
3. **Healthcare & Biotech Pipeline Catalysts:**
   - For Healthcare / Biotech names, call `get_clinical_trials` to map active Phase 2 / Phase 3 trials, enrollment status, primary completion dates, and sponsor pipeline breadth strictly as of `as_of_date`.
4. **Fundamental & Positioning Confirmation:**
   - Pair every catalyst with `get_fundamentals` (cash runway, FCF burn, valuation), `get_insider_signals` (confirming insider buying or absence of heavy selling), and `get_short_interest` (squeeze potential on positive catalyst resolution).

## Verification Guardrails
- Anchor every 13D, 8-K, contract award, and trial update to its public filing or disclosure date (`<= as_of_date`).
- When analyzing M&A targets or spinoffs historically, preserve delisted and acquired issuers using `get_universe` and `get_holding_period_returns`.

## Output Format
Output a right-aligned catalyst slate: Ticker, Catalyst Type (13D / M&A / Federal Contract / Phase 3 / Policy), Disclosure Date, Magnitude / Stake %, Valuation / Cash Runway, Short Interest %, and Next Expected Milestone.
