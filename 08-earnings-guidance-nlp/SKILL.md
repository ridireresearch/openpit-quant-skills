---
name: earnings-guidance-nlp
description: Run point-in-time earnings surprise, Post-Earnings Announcement Drift (PEAD), management guidance revision, and YoY 10-K/10-Q Risk-Factor textual diff ("Lazy Prices") event studies strictly as of filing UTC timestamps.
---

# Earnings Drift, Guidance Revisions & Filing NLP Playbook

Use this skill to study earnings surprises, guidance revisions, broker target shifts, and SEC textual changes strictly point-in-time (`accepted_at_utc <= as_of`).

## Core OpenPIT MCP Tool Sequence
1. **Exact Earnings & Release Timestamps:**
   - Call `get_earnings_releases` and `get_earnings_surprises` to anchor every event to the actual release timestamp (`accepted_at_utc`) rather than fiscal period end.
   - Always check whether the release occurred pre-market or after-hours so entry prices use the next tradable close (`t+1`) with zero intraday leakage.
2. **Management Guidance & Consensus Drift:**
   - Call `get_guidance_surprises`, `get_analyst_consensus`, and `get_broker_actions` (or `get_global_analyst_consensus` / `get_global_broker_actions` for ex-US names) strictly `<= as_of_date`.
   - Flag "beat-and-raise" vs. "beat-and-lower" divergence, where EPS beats headline consensus while forward guidance or broker revisions turn negative.
3. **10-K / 10-Q Textual Diff ("Lazy Prices"):**
   - Call `diff_sec_filing_sections` comparing the latest filing against the prior-year comparable filing strictly `<= as_of_date`.
   - Score material similarity drops and newly added risk terms (litigation, margin compression, customer concentration, liquidity, going concern).
4. **Post-Event Drift Measurement:**
   - Call `get_holding_period_returns` over `+1d`, `+5d`, `+21d`, and `+63d` post-release windows, benchmarked against `SPX` or sector peers via `run_signal_alpha_eval`.

## Verification Guardrails
- Never align earnings surprises to `period_end`; always use `accepted_at_utc` or `filing_date`.
- Separate pre-earnings anticipation (`t-5` to `t0`) from tradable post-earnings drift (`t+1` to `t+63`).

## Output Format
Present a right-aligned event summary table: Ticker, Filing Timestamp (UTC), EPS/Rev Surprise, Guidance Direction, 10-K/10-Q Similarity Drop, Broker Revision Delta, and Tradable `+5d` / `+21d` / `+63d` Excess Returns.
