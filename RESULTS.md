# RESULTS: Cross-Asset Volatility Regime Monitor (VIX, VIX3M, VXN, OVX, GVZ)

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-02 to 2026-12-16** (765 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **859**
- Holiday / all-missing rows dropped: **9**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **96**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **765**

## Period summary (2024-01-02 to 2026-12-16)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| S&P 500 Volatility (VIX) (`VIXCLS`) | 12.45 | 23.77 | +11.32 | 11.86 (2024-05-21) | 52.33 (2025-04-08) | 65 | Uptrend |
| S&P 500 3-Month Vol (VIX3M) (`VXVCLS`) | 15.26 | 24.51 | +9.25 | 13.95 (2024-05-21) | 41.50 (2025-04-08) | 68 | Uptrend |
| Nasdaq-100 Volatility (VXN) (`VXNCLS`) | 16.20 | 30.50 | +14.30 | 13.59 (2024-06-12) | 45.25 (2026-11-20) | 59 | Uptrend |
| Crude Oil Volatility (OVX) (`OVXCLS`) | 36.22 | 38.91 | +2.69 | 23.73 (2024-06-18) | 120.91 (2026-03-11) | 62 | Downtrend |
| Gold Volatility (GVZ) (`GVZCLS`) | 15.85 | 29.34 | +13.49 | 10.93 (2024-02-28) | 46.02 (2026-01-29) | 57 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| S&P 500 Volatility (VIX) | 2024 | 259 | 12.45 | 17.35 | +4.90 | 21 | 15 | 6 |
| S&P 500 Volatility (VIX) | 2025 | 258 | 17.35 | 14.95 | -2.40 | 21 | 14 | 7 |
| S&P 500 Volatility (VIX) | 2026 | 248 | 14.95 | 23.77 | +8.82 | 23 | 13 | 10 |
| S&P 500 3-Month Vol (VIX3M) | 2024 | 259 | 15.26 | 18.98 | +3.72 | 23 | 16 | 7 |
| S&P 500 3-Month Vol (VIX3M) | 2025 | 258 | 18.98 | 18.18 | -0.80 | 24 | 13 | 11 |
| S&P 500 3-Month Vol (VIX3M) | 2026 | 248 | 18.18 | 24.51 | +6.33 | 21 | 12 | 9 |
| Nasdaq-100 Volatility (VXN) | 2024 | 259 | 16.20 | 19.92 | +3.72 | 24 | 18 | 6 |
| Nasdaq-100 Volatility (VXN) | 2025 | 258 | 19.92 | 19.56 | -0.36 | 18 | 12 | 6 |
| Nasdaq-100 Volatility (VXN) | 2026 | 248 | 19.56 | 30.50 | +10.94 | 17 | 9 | 8 |
| Crude Oil Volatility (OVX) | 2024 | 259 | 36.22 | 30.02 | -6.20 | 17 | 13 | 4 |
| Crude Oil Volatility (OVX) | 2025 | 258 | 30.02 | 30.17 | +0.15 | 23 | 13 | 10 |
| Crude Oil Volatility (OVX) | 2026 | 248 | 30.17 | 38.91 | +8.74 | 22 | 15 | 7 |
| Gold Volatility (GVZ) | 2024 | 259 | 15.85 | 14.62 | -1.23 | 19 | 11 | 8 |
| Gold Volatility (GVZ) | 2025 | 258 | 14.62 | 23.92 | +9.30 | 20 | 17 | 3 |
| Gold Volatility (GVZ) | 2026 | 248 | 23.92 | 29.34 | +5.42 | 18 | 15 | 3 |

## Regime analysis (CBOE VIX terciles)

Tercile cut points computed from `VIXCLS` over the analysis window: Low <= **15.62**, Medium, High > **18.18**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| S&P 500 Volatility (VIX) | Low | 255 | 14.10 | -0.16 | +0.48 | 10 | 3.9% |
| S&P 500 Volatility (VIX) | Medium | 255 | 16.74 | -0.13 | +0.83 | 16 | 6.3% |
| S&P 500 Volatility (VIX) | High | 255 | 22.36 | +0.33 | +2.09 | 39 | 15.3% |
| S&P 500 3-Month Vol (VIX3M) | Low | 255 | 16.51 | -0.10 | +0.30 | 9 | 3.5% |
| S&P 500 3-Month Vol (VIX3M) | Medium | 255 | 19.23 | -0.07 | +0.50 | 15 | 5.9% |
| S&P 500 3-Month Vol (VIX3M) | High | 255 | 22.93 | +0.21 | +1.34 | 44 | 17.2% |
| Nasdaq-100 Volatility (VXN) | Low | 255 | 18.25 | -0.15 | +0.55 | 12 | 4.7% |
| Nasdaq-100 Volatility (VXN) | Medium | 255 | 21.64 | -0.13 | +0.87 | 14 | 5.5% |
| Nasdaq-100 Volatility (VXN) | High | 255 | 26.82 | +0.33 | +1.83 | 33 | 12.9% |
| Crude Oil Volatility (OVX) | Low | 255 | 33.88 | -0.14 | +1.04 | 10 | 3.9% |
| Crude Oil Volatility (OVX) | Medium | 255 | 42.62 | -0.25 | +1.84 | 21 | 8.2% |
| Crude Oil Volatility (OVX) | High | 255 | 51.06 | +0.40 | +2.75 | 31 | 12.2% |
| Gold Volatility (GVZ) | Low | 255 | 17.29 | -0.05 | +0.52 | 15 | 5.9% |
| Gold Volatility (GVZ) | Medium | 255 | 21.45 | -0.02 | +0.79 | 14 | 5.5% |
| Gold Volatility (GVZ) | High | 255 | 24.57 | +0.13 | +1.20 | 28 | 11.0% |
