---
name: pit-survivorship-audit
description: Verify survivorship-free index membership, exact SEC filing timestamps, and bitemporal restatement isolation using OpenPIT MCP. Use when auditing data integrity, proving zero lookahead bias, or debugging historical discrepancies.
---

# Point-in-Time & Survivorship Audit Playbook

Use this skill whenever you need hard proof that a backtest, factor panel, or research notebook has **zero survivorship bias** and **zero restatement leakage**.

## Step 1 — Audit Historical Universe Membership
Call `get_universe` for a major historical stress date (e.g., `2008-06-30` pre-Lehman or `2020-03-23T23:59:59Z` COVID bottom):

```json
{
  "tool": "get_universe",
  "arguments": {
    "index_code": "SPX",
    "as_of": "2020-03-23T23:59:59Z",
    "include_cik_bridge": true,
    "limit": 600
  }
}
```

**Supported multi-decade PIT indices:**
- `DJI`: 1979–2026 (Dow Jones 30)
- `SPX`: 1993–2026 (S&P 500)
- `MID`: 1995–2026 (S&P 400 MidCap)
- `NDX`: 1996–2026 (Nasdaq-100)
- `RAY` / `RUI` / `RUT`: 2005–2026 (Russell 3000 / 1000 / 2000)

**Checkpoints:**
- Verify `members_with_cik / total_members` is high (typically 95–100% for post-2005 SPX/NDX/RAY).
- Confirm later-failed or later-acquired constituents appear in the snapshot (e.g., `WM` in 2008; `UTX`, `RTN`, `AGN`, `TIF`, `XLNX`, `TWTR`, `ATVI`, `CERN`, `SIVB`, `FRC`, `PXD`, `DFS`, `HES` in 2020).

## Step 2 — Audit Filing Timestamp Cutoff Across the Panel
Call `get_pit_panel` with `as_of_dates=["2020-03-23T23:59:59Z"]` and core metrics (`revenue`, `operating_income`, `net_income`):
- Assert **zero rows** have `latest_source_published_at > as_of`.
- Confirm banks/insurers/financials gracefully return `null` on GAAP `operating_income` rather than fabricated numbers.

## Step 3 — Bitemporal Restatement Non-Leakage Proof
Query `get_fundamentals` twice for the **same fiscal period** (`period_end_from="2019-12-01"`, `period_end_to="2020-01-31"`) at two different `public_as_of` timestamps:
1. `public_as_of="2020-03-23T23:59:59Z"` (as originally filed).
2. `public_as_of="2025-12-31T23:59:59Z"` (after later spin-offs/discontinued-ops restatements).

**Canonical benchmark proofs (CIK `51143` IBM & CIK `101829` UTX/RTX):**
- **IBM FY2019 Revenue:** `$77.15B` as of `2020-03-23` (accession `0001558370-20-001334`) vs. `$57.71B` restated in `2022-02-22` after the Kyndryl spin-off (`-$19.43B` / `-25.2%` leakage prevented).
- **UTX FY2019 Revenue:** `$77.05B` as of `2020-03-23` (accession `0000101829-20-000013`) vs. `$45.35B` restated in `2022-02-11` after Carrier/Otis spin-offs (`-$31.70B` / `-41.1%` leakage prevented).

## Step 4 — Macro Publication-Lag Audit
Verify `get_macro_vintages(series="CPIAUCSL", as_of="2020-04-05", start_date="2020-01-01")` returns only Jan–Feb 2020 observations (`2` rows), while `as_of="2020-04-20"` unlocks March 2020 (`3` rows) strictly after the BLS release lag.
