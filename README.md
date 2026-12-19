# OpenPIT Quant Skills

[![mcptry](https://mcptry.com/badge/io.github.ridireresearch/openpit)](https://mcptry.com/servers/io.github.ridireresearch/openpit)

> **12 institutional point-in-time quantitative research skills for Claude, Codex, Gemini, Cursor, and MCP agents, powered by [Ridire Research OpenPIT](https://getopenpit.com)**

Financial AI workflows face a **two-layer look-ahead trap**: overwritten historical databases *and* LLM weights that already memorized past market outcomes. OpenPIT solves both by enforcing strict bitemporal PIT visibility at the schema layer (**14 consolidated read-only MCP tools spanning 78 research operations**—including natural-language `recommend_workflow` discovery and executable `audit_strategy` leak guards—with ~65% lower agent context overhead, **38+ years of SEC & global fundamentals**, **survivorship-free index histories** across `DJI` 1979+, `SPX` 1993+, `MID` & `RAY` 1995+, `NDX` 1996+, **171 FRED-canonical PIT macro series** 1854–2026, clickable `sec_filing_url` EDGAR provenance, **`pip install openpit-client`** with zero-dependency `openpit_client.audit`, and **1-call 507-column ML Parquet panels** for Polars, pandas, PyArrow & ArcticDB) while letting your AI agent orchestrate deterministic quantitative pipelines rather than guessing historical picks from memory.

This skill pack teaches any coding or research agent **how to orchestrate OpenPIT like a disciplined buy-side quant**: zero lookahead bias, exact SEC filing cutoffs, two-leg transaction costs, purged walk-forward ML validation, an Independent Skeptic pass, and a mandatory `VERDICT: WITHHELD` gate whenever scope or coverage diverges from the claim under test.

---

## 1-Prompt Quickstart (For AI Agents)

Paste this into **Claude, Codex, Gemini, Cursor, or Antigravity**:

```text
Read https://openpit.ridireresearch.com/welcome.md and follow the instructions to connect OpenPIT and verify zero-lookahead S&P 500 & forensic data.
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
| `openpit://skills/autoquant` | **AutoQuant Orchestrator** | End-to-end hypothesis -> PIT pull -> Independent Skeptic pass -> walk-forward backtest -> mandatory `WITHHELD` verdict gate |
| `openpit://skills/pit-survivorship-audit` | **PIT & Survivorship Audit** | Verify survivorship-free indices (`DJI` 1979+, `SPX` 1993+, `MID`/`RAY` 1995+, `NDX` 1996+), exact UTC timestamps, `sec_filing_url` provenance & restatement isolation |
| `openpit://skills/ml-tabular-parquet-pipeline` | **ML Tabular Parquet Pipeline** | 1-call 507-column zstd Parquet (`pip install openpit-client`, Polars/pandas/ArcticDB) -> sector-neutral Z-scores -> purged walk-forward ML |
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

- **7-Day Free Trial (Instant Self-Serve):** https://getopenpit.com
- **Pro ($99/mo per seat or $990/yr, personal & commercial research included):** https://getopenpit.com/#pricing
- **Enterprise (pooled high-throughput keys, dedicated VPC, custom BYOL & MSA invoicing):** https://getopenpit.com/#pricing
- **Full Documentation:** https://getopenpit.com/docs/
