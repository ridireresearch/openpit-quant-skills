---
name: ml-tabular-parquet-pipeline
description: Build leak-free cross-sectional ML equity models using OpenPIT's 1-call 506-column zstd Parquet export and build_factor_panel. Use for LightGBM, XGBoost, CatBoost, ridge/elastic-net, or neural tabular alpha pipelines.
---

# ML Tabular Parquet Pipeline Playbook

Use this skill to go from raw OpenPIT data to a leak-free, purged walk-forward cross-sectional ML strategy in minutes.

## Step 1 — Pull the 1-Call 506-Column ML Parquet
Use `POST https://api.ridireresearch.com/v1/research/panels` with `metric_preset="institutional_full"`, `include_prices_and_ratios=true`, and `response_format="parquet"`:

```python
import io
import httpx
import polars as pl

resp = httpx.post(
    "https://api.ridireresearch.com/v1/research/panels",
    headers={"Authorization": f"Bearer {OPENPIT_API_KEY}"},
    json={
        "universe": "SPX",
        "as_of_dates": ["2020-06-30", "2020-12-31", "2021-06-30", "2021-12-31"],
        "metric_preset": "institutional_full",
        "include_prices_and_ratios": True,
        "response_format": "parquet",
    },
    timeout=180.0,
)
resp.raise_for_status()
df = pl.read_parquet(io.BytesIO(resp.content))
# Returns ~506 columns: 16 metadata/timestamp + 148 GAAP/status + 342 derived.* features
```

For single-date multi-domain matrices (including 13F, N-PORT, Form 4 insiders, FINRA short interest, dark pool share, Piotroski F-Score, Altman Z, and GICS sector Z-scores), call MCP tool `build_factor_panel(universe="SPX", as_of_date="2024-05-15", include_smart_money=True, include_sector_zscores=True, limit=600)`.

## Step 2 — Target Construction (Zero Leakage)
- Compute forward holding-period returns strictly from `as_of_date + 1 trading day` to `next_rebalance_date` using `get_holding_period_returns` (avoid same-day close-to-close contamination if signals depend on closing prices).
- Prefer **cross-sectionally ranked** or **sector-demeaned excess forward returns** as the ML regression target so the model learns relative alpha rather than market beta.

## Step 3 — Cross-Sectional Preprocessing (Per `as_of_date` Only!)
Never compute global means/stds across time:
1. Filter out `*_status` string columns and raw unscaled dollar levels (keep ratios, yields, margins, growth rates, turnover, accruals, and `derived.*` features).
2. Within each `(as_of_date, gics_sector)` slice (falling back to full cross-section if sector `n < 5`):
   - Winsorize raw features at `[2.5%, 97.5%]`.
   - Standardize to Z-scores (or percentile ranks in `[-1, +1]`).
   - Impute remaining sector-specific structural `null`s (e.g., bank `gross_profitability`) with `0.0` (sector median) + keep missingness handled natively by tree models.
3. Verify share-reconciled market caps (`reconcile_pit_shares` runs automatically inside OpenPIT to eliminate SEC cover-page share typos).

## Step 4 — Purged Walk-Forward Validation
- Use **expanding or rolling time-series splits** with an **embargo / purge gap** equal to the forward return horizon (e.g., 21 trading days for monthly rebalance, 63 trading days for quarterly rebalance).
- Keep tree complexity conservative (`max_depth=3..4`, `min_child_samples=30..50`, L2 regularization) to prevent overfitting on noisy cross-sectional equity returns.
- Evaluate on **out-of-sample Rank IC, ICIR, long-short net Sortino/Sharpe (15 bps two-leg TC), quantile monotonicity, and feature-importance stability across folds**.

## Step 5 — Downstream Python Library Traps (Never Violate)
Even on a strictly point-in-time OpenPIT Parquet panel, downstream Python libraries silently inject look-ahead bias if called with defaults:
1. **`pandas` stacked-panel bleed:** Never call `.rolling()`, `.shift()`, `.pct_change()`, `.diff()`, or `.ffill()` directly on a multi-ticker DataFrame—always sort by `['entity_id', 'as_of_date']` and wrap in `.groupby('entity_id')` so one issuer's history never leaks into the next.
2. **`scikit-learn` / `LightGBM` global preprocessing:** Never run `StandardScaler().fit_transform(df)`, `SimpleImputer().fit_transform(df)`, or full-sample quantile binning across all dates. Fit scalers/imputers strictly inside each purged training fold or within a single `as_of_date` cross-section.
3. **`vectorbt` same-bar close fills:** `Portfolio.from_signals(close, entries, exits)` defaults to executing at the signal bar's own close (`price=close`), injecting 1-bar look-ahead bias. Always shift trade signals by `+1` bar or execute at next-bar open (`open.shift(-1)` aligned causally).
4. **`alphalens-reloaded` unlagged forward returns:** Ensure factor values indexed on date `t` are strictly known before the return start price on `t` (lag signals formed at `t` close to `t+1` before passing to `get_clean_factor_and_forward_returns`).
5. **`empyrical` / `quantstats` risk-free rate scaling:** Never pass an annualized T-bill rate (e.g., `0.045`) where a per-period daily/monthly rate is expected—divide by `periods_per_year` (e.g., `0.045 / 252`).
6. **Backward-fill & centered windows:** Ban `.bfill()`, `.shift(-k)` in feature code, and `.rolling(..., center=True)`.

## Step 6 — Mandatory Executable Integrity Audit (`openpit.audit`)
Before trusting any local Python ML or backtest result, run OpenPIT's deterministic zero-GPU audit suite:

```python
from openpit.client.audit import AuditBundle, check

report = check(
    AuditBundle(
        panel=df,
        signal_fn=compute_features_and_signal,
        returns=oos_net_returns,
        turnover=two_way_turnover,
        rf=0.045,
        rf_unit="annualized",
        periods_per_year=12,
        cost_floor_bps=15.0,
        entity_pnl=per_ticker_pnl,
        shifted_returns=lagged_execution_returns,
    )
)
print(report.summary(required=["assert_causal", "assert_group_isolation", "check_pit_timestamps", "check_panel_coverage", "cost_curve"]))
```

Any `FAIL` forces `VERDICT: FAIL`; any missing required artifact returns `INCOMPLETE` and forces `VERDICT: WITHHELD` (never silently passes). Over MCP without local Python, run `run_backtest(operation="audit_strategy", ...)`.
