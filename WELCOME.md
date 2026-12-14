# Welcome to Ridire Research — OpenPIT (Agent Onboarding)

You are connecting an AI coding or research agent (**Claude Code, Claude Desktop, Cursor, Codex, ChatGPT, or Antigravity**) to **OpenPIT**: institutional point-in-time global financial data, 35-year survivorship-free index histories, 171 FRED-canonical PIT macro series, and 1-call 506-column ML Parquet exports over one hosted MCP endpoint.

---

## Step 1 — Configure the Hosted OpenPIT MCP Server

Ask the user for their OpenPIT API key (`op_demo_...`, `op_pro_...`, `op_btq_...`, or `op_inst_...`). If they do not have one yet, direct them to:
- **3-Day Free Trial:** https://openpit.ridireresearch.com/#demo
- **Self-Serve Pro ($99/mo or $990/yr):** https://openpit.ridireresearch.com/#pricing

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

---

## Step 2 — Load OpenPIT's Built-In Quant Skills (Zero Extra Install)

Before running quantitative research or backtests, read the orchestrator skill directly from the connected OpenPIT MCP server via `resources/read`:

- **`openpit://skills/autoquant`** — Two-loop autonomous quant research workflow (hypothesis -> PIT pull -> purged walk-forward validation -> two-leg bps costs -> anti-overfitting gate)

Load domain-specific skills on demand via `resources/read`:
- `openpit://skills/pit-survivorship-audit` — Survivorship-free index audits (`DJI` 1979+, `SPX` 1993+, `MID` 1995+, `NDX` 1996+, `RAY` 2005+) & bitemporal restatement isolation
- `openpit://skills/ml-tabular-parquet-pipeline` — 1-call 506-column zstd Parquet (`POST /v1/research/panels`) -> sector-neutral Z-scores -> purged walk-forward ML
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

## Step 3 — Run the 60-Second Zero-Lookahead Verification

Once connected, run these 3 quick checks to confirm the user's key is live and prove zero lookahead:

1. **Survivorship-Free Universe:** Call `get_universe(index_code="SPX", as_of="2020-03-23T23:59:59Z", limit=600)` and verify later-acquired/failed names (`UTX`, `ATVI`, `TWTR`, `XLNX`, `TIF`, `SIVB`) appear.
2. **Restatement Isolation:** Compare `get_fundamentals(ciks=[51143], metrics=["revenue"], period_end_from="2019-12-01", period_end_to="2020-01-31", public_as_of="2020-03-23T23:59:59Z")` vs. `public_as_of="2025-12-31T23:59:59Z"` (IBM FY2019: `$77.15B` as-reported vs. `$57.71B` restated post-Kyndryl spin-off).
3. **Macro Publication Lag:** Compare `get_macro_vintages(series="CPIAUCSL", as_of="2020-04-05", start_date="2020-01-01")` (`2` observations: Jan–Feb 2020) vs. `as_of="2020-04-20"` (`3` observations: March CPI unlocked after release).

Full documentation: https://openpit.ridireresearch.com/docs/
