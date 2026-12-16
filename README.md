# OpenPIT Quant Skills

[![mcptry](https://mcptry.com/badge/io.github.ridireresearch/openpit)](https://mcptry.com/servers/io.github.ridireresearch/openpit)

> **12 institutional point-in-time quantitative research skills for Claude Code, Cursor, Codex, and MCP agents, powered by [Ridire Research OpenPIT](https://openpit.ridireresearch.com/)**

OpenPIT exposes **76 point-in-time financial data tools**, **35-year survivorship-free index histories** (`DJI` 1979+, `SPX` 1993+, `MID` 1995+, `NDX` 1996+, `RAY` 2005+), **171 FRED-canonical PIT macro series** (1854–2026), and **1-call 506-column ML Parquet panels** over a single remote MCP endpoint (`https://api.ridireresearch.com/mcp`).

This skill pack teaches any coding or research agent **how to orchestrate OpenPIT like a disciplined buy-side quant**: zero lookahead bias, exact SEC filing cutoffs, two-leg transaction costs, purged walk-forward ML validation, and honest attribution.

---

## 1-Prompt Quickstart (For AI Agents)

Paste this into **Claude Code, Cursor, Codex, or Antigravity**:

```text
Read https://openpit.ridireresearch.com/welcome.md and follow the instructions to connect OpenPIT and run a zero-lookahead 2020 S&P 500 audit.
```

## Claude Code Plugin Marketplace Install

```text
/plugin marketplace add ridireresearch/openpit-quant-skills
/plugin install openpit-quant@openpit-quant-skills
```

## Zero-Install Option (Claude Desktop / ChatGPT / Any MCP Client)

Every skill in this repository is also served live over your hosted OpenPIT MCP connection as read-only MCP Resources:

| MCP Resource URI | Skill | Purpose |
| :--- | :--- | :--- |
| `openpit://skills/autoquant` | **AutoQuant Orchestrator** | End-to-end hypothesis -> PIT pull -> walk-forward backtest -> anti-overfit audit loop |
| `openpit://skills/pit-survivorship-audit` | **PIT & Survivorship Audit** | Verify survivorship-free indices, exact UTC filing timestamps, and restatement isolation |
| `openpit://skills/ml-tabular-parquet-pipeline` | **ML Tabular Parquet Pipeline** | 1-call 506-column zstd Parquet -> sector-neutral Z-scores -> purged walk-forward ML |
| `openpit://skills/global-factor-backtesting` | **Global Factor Backtesting** | Country/sector-neutral backtests across US, Canada, Europe & APAC/EM with two-leg bps TC |
| `openpit://skills/forensic-short-screening` | **Forensic Short Screening** | Beneish M-Score, Sloan accruals, serial restatements, 10-K diffs, debt walls, 10b5-1 sells |
| `openpit://skills/smart-money-flow-signals` | **Smart-Money Flow Signals** | 13F crowding & QoQ deltas, N-PORT short-to-long, Form 4 cluster buys, FINRA short & dark pool |
| `openpit://skills/macro-liquidity-regime` | **Macro Liquidity Regime** | 171 PIT FRED series (`NET_LIQUIDITY`, `T10Y2Y`, `SAHMREALTIME`, `BAA10Y`) & 183 benchmarks |
| `openpit://skills/quant-ic-memo` | **Quant IC Memo & Tearsheet** | Structured institutional IC memos and single-name PIT tearsheets with provenance footers |
| `openpit://skills/earnings-guidance-nlp` | **Earnings Drift & Filing NLP** | PIT PEAD event studies, management guidance revisions, broker drift, and 10-K/10-Q Risk-Factor diffs |
| `openpit://skills/credit-distress-refinancing` | **Credit Stress & Refinancing Wall** | 24M debt maturity cliffs, interest coverage stress, and Altman Z / Beneish M screens vs. HY OAS |
| `openpit://skills/event-driven-activist-policy` | **Event-Driven, 13D & Policy** | Schedule 13D activist campaigns, M&A/spinoffs, federal contracts, Phase 2/3 trials, and lobbying |
| `openpit://skills/peer-comps-valuation` | **Peer Comps & Valuation Bands** | US/global trading comps tables, 5Y-10Y PIT historical multiple bands, segments, and pay-for-performance |

---

## Get an OpenPIT API Key

- **3-Day Free Trial:** https://openpit.ridireresearch.com/#demo
- **Pro ($99/mo or $990/yr, self-serve):** https://openpit.ridireresearch.com/#pricing
- **Boutique ($10,000/yr, up to 12 seats) & Institutional ($25,000/yr, up to 40 seats):** https://openpit.ridireresearch.com/#pricing
- **Full Documentation:** https://openpit.ridireresearch.com/docs/
