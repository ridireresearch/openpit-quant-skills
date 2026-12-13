---
name: smart-money-flow-signals
description: Combine SEC Form 13F crowding and QoQ manager deltas, Form N-PORT mutual-fund/ETF short-to-long positioning, Form 4 discretionary insider cluster buys, Schedule 13D activist stakes, and FINRA short/dark-pool flows strictly honoring publication lags.
---

# Smart-Money & Microstructure Flow Signals Playbook

Use this skill to construct institutional positioning, crowding, and insider-conviction signals with zero publication-lag leakage.

## Strict Publication-Lag Discipline (Built Into OpenPIT)
Never align flows to quarter-end or trade-date without accounting for when the market actually saw the filing:
- **SEC Form 13F:** Visible strictly on or after `filing_date` (~45-day lag after quarter end).
- **SEC Form N-PORT:** Visible strictly on or after `public_available_date` (~60-day lag after quarter end).
- **SEC Form 4 Insiders:** Visible strictly on `accepted_at_utc` (~2 business days after trade).
- **FINRA Bi-Monthly Short Interest:** Visible strictly on FINRA publication date (~8 business days after settlement).
- **FINRA Weekly ATS / Dark Pool:** Visible strictly on `initial_published_date` (2-week Tier-1 / 4-week Tier-2 lag).

## Core OpenPIT MCP Tools
1. **13F Institutional Crowding & Breadth:**
   - `get_hf_crowding_signals` & `get_institutional_ownership(cusips=..., as_of_date=...)`: Track `manager_count`, `qoq_manager_delta` (breadth expansion vs. institutional exit), and `hhi_concentration`.
   - `get_13f_top_holders(cusip=..., as_of_date=...)` and `get_manager_portfolio(manager_cik=..., as_of_date=...)` for single-name conviction checks.
2. **Discretionary Insider Cluster Buys:**
   - `get_insider_signals(ciks=..., as_of_date=..., window_days=90)`: Filter for `officer_buyers >= 3` and high `discretionary_buy_ratio` (excluding automatic 10b5-1 trades and option exercises).
3. **Activist Campaigns:**
   - `get_activist_13d(as_of_date=...)`: Identify fresh Schedule 13D / 13D-A filings (`> 5%` ownership with Item 4 strategic thesis).
4. **Short & Dark-Pool Microstructure:**
   - `get_short_interest`, `get_short_volume`, and `get_dark_pool_activity` (or bundled automatically via `build_factor_panel(..., include_smart_money=True)`).

## High-Signal Composite Pattern
Look for **un-crowded fundamental inflections**:
- Positive quality/FCF sector Z-score (`> +0.5σ`),
- Rising 13F manager breadth (`qoq_manager_delta > 0`) with low concentration (`hhi` below median),
- Discretionary C-suite cluster buying (`officer_buyers >= 2`),
- Declining short interest or elevated dark-pool institutional accumulation.
