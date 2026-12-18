# Market Briefing Memo: Cross-Asset Volatility Regime Monitor (VIX, VIX3M, VXN, OVX, GVZ)

**As of 2026-12-16**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-16**, **S&P 500 Volatility (VIX) (`VIXCLS`)** stood at **23.77**, a move of **+11.32** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **65** unusual-move alerts flagged across the 765-trading day window.

## Current dashboard snapshot

- **S&P 500 Volatility (VIX) (`VIXCLS`)**: latest **23.77** (+11.32 since end-2023), range 11.86 to 52.33, currently in **Uptrend** (MA20: 24.23, MA50: 21.18).
- **S&P 500 3-Month Vol (VIX3M) (`VXVCLS`)**: latest **24.51** (+9.25 since end-2023), range 13.95 to 41.50, currently in **Uptrend** (MA20: 24.30, MA50: 21.96).
- **Nasdaq-100 Volatility (VXN) (`VXNCLS`)**: latest **30.50** (+14.30 since end-2023), range 13.59 to 45.25, currently in **Uptrend** (MA20: 32.83, MA50: 29.53).
- **Crude Oil Volatility (OVX) (`OVXCLS`)**: latest **38.91** (+2.69 since end-2023), range 23.73 to 120.91, currently in **Downtrend** (MA20: 43.57, MA50: 49.77).
- **Gold Volatility (GVZ) (`GVZCLS`)**: latest **29.34** (+13.49 since end-2023), range 10.93 to 46.02, currently in **Uptrend** (MA20: 30.92, MA50: 26.82).

## Extremes and risk alerts

- **S&P 500 Volatility (VIX) period low**: 11.86 on **2024-05-21**.
- **S&P 500 Volatility (VIX) period high**: 52.33 on **2025-04-08**.
- **Regime thresholds (CBOE VIX)**: Low <= **15.62**, High > **18.18**.

## What to watch

- Whether VIX rises above VIX3M (term-structure backwardation), a hallmark of acute market stress.
- Whether oil (OVX) and gold (GVZ) volatility spike alongside equity volatility.

*Data: Federal Reserve Bank of St. Louis (FRED) series VIXCLS, VXVCLS, VXNCLS, OVXCLS, GVZCLS. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
