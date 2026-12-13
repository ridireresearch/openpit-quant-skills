---
name: macro-liquidity-regime
description: Query OpenPIT's 171 FRED-canonical point-in-time macro series (1854-2026) and 183 multi-decade market benchmarks (1885-2026) to classify macro liquidity, inflation, credit-spread, and yield-curve regimes with zero publication-lag lookahead.
---

# Macro Liquidity & Factor Regime Playbook

Use this skill to condition equity factor exposures, gross/net book sizing, or multi-asset allocations strictly on macro data that was actually published on or before `as_of`.

## Step 1 — Discover Available PIT Macro Series
Call `discover_macro_series` (optional `domain` or keyword query) across OpenPIT's **171 FRED-canonical series** (639k+ PIT-lagged observations from `1854` to present):
- **Fed Liquidity & Policy:** `WALCL`, `WTREGEN`, `RRPONTSYD`, `NET_LIQUIDITY` (derived Fed balance sheet − TGA − RRP), `DFF`, `SOFR`.
- **Yield Curve & Rates:** `DGS2`, `DGS10`, `DGS30`, `T10Y2Y`, `T10Y3M`, `DFII10` (10Y TIPS real yield), `T10YIE` (10Y breakeven inflation).
- **Credit & Financial Conditions:** `BAA10Y`, `AAA10Y`, `BAMLH0A0HYM2` (HY OAS), `NFCI` (Chicago Fed Financial Conditions), `DRTSCILM` (SLOOS bank lending tightening).
- **Growth, Labor & Recession:** `GDPC1`, `INDPRO`, `PAYEMS`, `UNRATE`, `ICSA` (weekly jobless claims), `SAHMREALTIME`, `USREC`.
- **Inflation & Housing:** `CPIAUCSL`, `CPILFESL`, `PCEPILFE`, `MORTGAGE30US`, `CSUSHPINSA`, `UMCSENT`.
- **Multi-Decade Market Benchmarks (`183` symbols, `1885–2026`):** `^DJI` (1885+), `^GSPC` (1927+), `^NDX`, `^RUT`, `^VIX`, `GC=F` (Gold), `CL=F` (WTI), `BTC-USD`, 41 daily FX pairs, and all 11 GICS Sector SPDR ETFs.

## Step 2 — Pull Strictly PIT Vintages
Call `get_macro_vintages(series="CPIAUCSL", as_of="2020-04-05", start_date="2019-01-01")` (note `series` is a single series ID string per call) or `get_macro_regime(as_of_date=...)` for an instant composite snapshot.

**Zero-Lookahead Rule:** Every observation returned by `get_macro_vintages` is filtered by `observation_date <= as_of AND known_from <= as_of`. Always cite both `observation_date` and `known_from` when presenting historical macro regimes.

## Step 3 — Four-Quadrant Regime Framing
Classify any historical or live `as_of` date across 4 orthogonal axes:
1. **Liquidity Impulse:** 13-week change in `NET_LIQUIDITY` (Expanding vs. Contracting).
2. **Credit Stress:** `BAA10Y` / HY OAS level and 3-month change + `NFCI` (`> 0` tightening).
3. **Curve & Recession Signal:** `T10Y2Y` / `T10Y3M` slope + `SAHMREALTIME` (`>= 0.50` recession trigger).
4. **Inflation Trend:** YoY `CPIAUCSL` / `PCEPILFE` vs. 6-month trend (`T10YIE` expectations).

Use regimes to explain factor rotation (e.g., High-Quality/Low-Leverage outperforming in widening-credit/contracting-liquidity regimes vs. Deep Value/Cyclicals leading in early recovery).
