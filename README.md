# Cross-Asset Volatility Regime Monitor (VIX, VIX3M, VXN, OVX, GVZ)

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Monitors implied volatility across equities (S&P 500 VIX, 3-month VIX3M, Nasdaq-100 VXN), crude oil (OVX), and gold (GVZ) to distinguish equity-specific selloffs from broad cross-asset volatility regimes.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-16`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-02 to 2026-12-16)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **765 trading days** analyzed (`2024-01-02` to `2026-12-16`), with **0** missing values remaining after cleaning.
- **S&P 500 Volatility (VIX) (`VIXCLS`)**: latest **23.77** (+11.32 vs end-2023), currently in **Uptrend**.
- **Period range for S&P 500 Volatility (VIX)**: low of **11.86** (2024-05-21) to high of **52.33** (2025-04-08).
- **Unusual-move alerts**: **65** flagged for `VIXCLS` (|change| > 2x prior 20-period std dev).
- **S&P 500 3-Month Vol (VIX3M) (`VXVCLS`)**: latest **24.51** (+9.25 since end-2023).
- **Nasdaq-100 Volatility (VXN) (`VXNCLS`)**: latest **30.50** (+14.30 since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `VIXCLS` | S&P 500 Volatility (VIX) | Daily close, index | [VIXCLS](https://fred.stlouisfed.org/series/VIXCLS) | 2026-12-18 04:46 CT | 1990-01-02 to 2026-12-16 |
| `VXVCLS` | S&P 500 3-Month Vol (VIX3M) | Daily close, index | [VXVCLS](https://fred.stlouisfed.org/series/VXVCLS) | 2026-12-18 04:46 CT | 2007-12-04 to 2026-12-16 |
| `VXNCLS` | Nasdaq-100 Volatility (VXN) | Daily close, index | [VXNCLS](https://fred.stlouisfed.org/series/VXNCLS) | 2026-12-18 04:46 CT | 2001-02-02 to 2026-12-16 |
| `OVXCLS` | Crude Oil Volatility (OVX) | Daily close, index | [OVXCLS](https://fred.stlouisfed.org/series/OVXCLS) | 2026-12-18 04:46 CT | 2007-05-10 to 2026-12-16 |
| `GVZCLS` | Gold Volatility (GVZ) | Daily close, index | [GVZCLS](https://fred.stlouisfed.org/series/GVZCLS) | 2026-12-18 04:46 CT | 2008-06-03 to 2026-12-16 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `CBOE VIX` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
