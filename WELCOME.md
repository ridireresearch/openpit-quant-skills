# Welcome to Ridire Research — OpenPIT (Agent Onboarding)

You are connecting an AI coding or research agent (**Claude, Codex, Gemini, Cursor, Python, or another MCP-compatible interface**) to **OpenPIT**: institutional point-in-time global financial data that solves the **two-layer look-ahead trap** (schema-enforced bitemporal PIT visibility + agent-orchestrated deterministic quantitative pipelines over 507-column ML Parquet, **14 consolidated read-only MCP tools spanning 78 research operations**, natural-language workflow discovery via `recommend_workflow`, executable leak guards via `audit_strategy` / `openpit_client.audit`, clickable `sec_filing_url` EDGAR provenance, and AutoQuant's Independent Skeptic & `WITHHELD` verdict gate). Zero prompt storage, zero model training.

---

## Step 1 — Configure the Hosted OpenPIT MCP Server

Ask the user for their OpenPIT API key (`op_demo_...`, `op_pro_...`, `op_btq_...`, or `op_inst_...`). If they do not have one yet, direct them to:
- **7-Day Free Trial:** https://getopenpit.com/#demo
- **Self-Serve Pro ($99/mo or $990/yr):** https://getopenpit.com/#pricing

Add the following remote Streamable HTTP MCP server to the user's client config (Claude Desktop, Cursor `~/.cursor/mcp.json`, Claude Code `.mcp.json`, or equivalent):

```json
{
  "mcpServers": {
    "openpit": {
      "url": "https://api.ridireresearch.com/mcp",
      "headers": {
        "Authorization": "Bearer <OPENPIT_API_KEY>"
      }
    }
  }
}
```

Verify connectivity via `GET https://api.ridireresearch.com/mcp/info` (public) or `initialize` + `tools/list` on `POST https://api.ridireresearch.com/mcp`.

> **Low-Context 14-Tool Surface:** `tools/list` exposes **14 orthogonal domain tools** (`discover_catalog`, `resolve_securities`, `get_fundamentals`, `get_pit_panel`, `get_market_prices`, `get_institutional_flows`, `get_insider_and_short_flows`, `get_sec_filings`, `get_forensics_and_credit`, `get_estimates_and_comps`, `get_macro_and_regime`, `screen_equities`, `run_backtest`, `get_alt_catalysts`) with an explicit `operation` enum (~65% lower context overhead). Direct calls to all **78 underlying operation names** also remain 100% supported for backward compatibility. Call `discover_catalog(operation="recommend_workflow", query="<your task>")` anytime to map a plain-English quant prompt to exact `(tool, operation)` calls and skills, and `run_backtest(operation="audit_strategy", ...)` to verify zero leakage and cost survival.

---

## Step 2 — Load OpenPIT's Built-In Quant Skills (Zero Extra Install)

Before running quantitative research or backtests, read the semantic map and orchestrator skill directly from the connected OpenPIT MCP server via `resources/read`:

- **`openpit://catalog/semantic-map`** — Compact financial semantic map translating plain-English buy-side concepts, entity join keys (`CIK`/`CUSIP`/`symbol`), statutory PIT visibility lags, and `compact=true`/`fields=[...]` token-budget controls into exact OpenPIT tools & IDs
- **`openpit://skills/autoquant`** — Two-loop autonomous quant research workflow (protocol lock -> PIT pull -> independent skeptic pass -> purged walk-forward validation -> two-leg bps costs -> mandatory `WITHHELD` verdict gate on scope mismatch)

Load domain-specific skills on demand via `resources/read`:
- `openpit://skills/pit-survivorship-audit` — Survivorship-free index audits (`DJI` 1979+, `SPX` 1993+, `MID` & `RAY` 1995+, `NDX` 1996+) & bitemporal restatement isolation
- `openpit://skills/ml-tabular-parquet-pipeline` — 1-call 507-column zstd Parquet (`POST /v1/research/panels` or `pip install openpit-client`) -> sector-neutral Z-scores -> purged walk-forward ML
- `openpit://skills/global-factor-backtesting` — Country/sector-neutral multi-factor backtesting across US, Canada, Europe & APAC/EM with two-leg transaction costs
- `openpit://skills/forensic-short-screening` — Beneish M-Score, Sloan accruals, serial restatements, YoY 10-K risk-factor diffs, debt walls & 10b5-1 insider sales
- `openpit://skills/smart-money-flow-signals` — 13F crowding/QoQ deltas, N-PORT short-to-long, Form 4 cluster buys, Schedule 13D activists & FINRA short/dark-pool flows
- `openpit://skills/macro-liquidity-regime` — 171 FRED-canonical PIT macro series (1854–2026) & 183 benchmarks (1885–2026)
- `openpit://skills/quant-ic-memo` — Institutional IC memo & single-name PIT tearsheet format
- `openpit://skills/earnings-guidance-nlp` — PIT earnings drift (PEAD), management guidance revisions, broker target drift & YoY 10-K/10-Q Risk-Factor textual diffs
- `openpit://skills/credit-distress-refinancing` — 24M debt refinancing walls, interest coverage stress & Altman Z / Beneish M screens conditioned on PIT HY spreads
- `openpit://skills/event-driven-activist-policy` — Schedule 13D activist campaigns, M&A/spinoffs, federal contract awards, Phase 2/3 clinical trials & corporate lobbying
- `openpit://skills/peer-comps-valuation` — US/global public trading comps tables, 5Y-10Y PIT multiple bands, segment breakdowns & pay-for-performance audits

---

## Step 3 — Run 3 High-Signal Live Research Demos

Once connected, offer the user any of these 3 live demos to prove the key works and showcase OpenPIT's institutional workflows:

1. **Forensic Red-Flag & Smart-Money Radar:** Load `openpit://skills/forensic-short-screening`, run `get_forensic_accounting_score` and `get_hf_crowding_signals` on `["NVDA", "SMCI", "INTC", "BA", "CVS"]` as of `2025-12-31`, plus `get_refinancing_wall_risk` on `"BA"`, and rank accounting risk, 13F crowding, and non-10b5-1 insider flows with clickable `sec_filing_url` links.
2. **Macro Liquidity Regime + European Quality-Value Backtest:** Load `openpit://skills/macro-liquidity-regime`, call `get_cross_asset_liquidity_regime` and `get_cftc_cot_positioning(market="SPX")`, then call `screen_global_equities(region="EUROPE", min_market_cap_usd=2000000000, min_roe=0.15, max_pe=20)` and run a country-neutral Europe multi-factor backtest (`50% earnings_yield + 50% roe`, `15 bps` costs).
3. **2008 Crisis Survivorship & Restatement Isolation:** Compare `get_universe(index_code="SPX", as_of="2007-12-31")` vs `as_of="2008-12-31"` (Bear Stearns & WaMu present pre-crisis, cleanly exited by year-end 2008) and compare IBM FY2020 revenue as filed on `2021-03-15` vs restated on `2022-03-15`.

Python SDK: `pip install openpit-client` (https://pypi.org/project/openpit-client/)
Homepage & Free Trial: https://getopenpit.com
Full documentation: https://getopenpit.com/docs/
