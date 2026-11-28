# Market data snapshot

**Generated:** 2026-11-28T17:29:36+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 24 / 24

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 358.54 | 343.48 | 331.61 | 304.82 | +17.62% | 0.50x | falling | falling | -0.0390 |
| **AMD** | 424.54 | 545.94 | 520.76 | 434.01 | -2.18% | 0.81x | falling | falling | -0.0749 |
| **AMZN** | 254.12 | 255.17 | 255.44 | 246.03 | +3.29% | 0.65x | falling | falling | -0.1704 |
| **BLK** | 1,166.96 | 1,128.09 | 1,116.70 | 1,070.34 | +9.03% | 0.57x | falling | falling | -0.2234 |
| **BRK.B** | 580.79 | 541.84 | 523.32 | 504.08 | +15.22% | 0.55x | rising | rising | +0.0718 |
| **CAT** | 561.74 | 695.10 | 768.91 | 800.10 | -29.79% | 0.67x | falling | falling | -0.1787 |
| **GOOGL** | 274.96 | 316.79 | 331.28 | 336.14 | -18.20% | 0.74x | falling | falling | -0.3079 |
| **INTC** | 57.40 | 86.67 | 91.92 | 87.70 | -34.55% | 0.66x | falling | falling | -0.1152 |
| **META** | 628.96 | 671.35 | 639.02 | 627.33 | +0.26% | 0.56x | falling | falling | -0.1920 |
| **MSFT** | 492.85 | 519.45 | 490.97 | 445.33 | +10.67% | 0.46x | falling | falling | -0.1772 |
| **MU** | 646.95 | 888.86 | 907.82 | 777.66 | -16.81% | 0.82x | falling | falling | -0.1205 |
| **NVDA** | 150.49 | 202.28 | 208.08 | 202.68 | -25.75% | 1.13x | falling | falling | -0.1111 |
| **O** | 60.51 | 56.79 | 59.70 | 61.36 | -1.39% | 0.43x | rising | rising | +0.1232 |
| **PLTR** | 172.17 | 182.46 | 169.87 | 154.48 | +11.45% | 0.50x | falling | falling | -0.0444 |
| **QQQ** | 650.99 | 705.73 | 707.86 | 683.69 | -4.78% | 0.86x | falling | falling | -0.2291 |
| **ROKU** | 160.52 | 155.39 | 150.86 | 129.38 | +24.07% | 0.00x | rising | rising | +0.0356 |
| **SCHD** | 35.67 | 34.42 | 34.18 | 32.86 | +8.54% | 0.64x | rising | rising | +0.0182 |
| **SMH** | 440.06 | 538.70 | 552.09 | 525.78 | -16.30% | 0.80x | falling | falling | -0.1755 |
| **SPY** | 728.32 | 757.20 | 758.37 | 733.34 | -0.68% | 0.86x | falling | falling | -0.2418 |
| **TSLA** | 400.00 | 377.84 | 364.47 | 381.00 | +4.99% | 0.72x | falling | rising | +0.0038 |
| **UNH** | 351.41 | 386.01 | 395.72 | 369.90 | -5.00% | 0.54x | falling | falling | -0.0297 |
| **VNQ** | 96.24 | 92.98 | 95.37 | 95.03 | +1.28% | 0.44x | rising | rising | +0.1014 |
| **XLK** | 160.15 | 182.32 | 182.68 | 171.63 | -6.69% | 0.73x | falling | falling | -0.2184 |
| **XLU** | 43.73 | 42.10 | 43.00 | 44.33 | -1.35% | 0.57x | rising | rising | +0.0590 |

## Validation vs Twelve Data's own OBV / AD endpoints

Absolute levels are expected to differ (both are cumulative from an arbitrary
start). Only DIRECTION must agree. A mismatch means something is wrong.

- **AAPL** — ✅ pass
  - `obv`: ours **falling** vs theirs **falling**
  - `ad`: ours **falling** vs theirs **falling**
- **QQQ** — ✅ pass
  - `obv`: ours **falling** vs theirs **falling**
  - `ad`: ours **falling** vs theirs **falling**

---

_Automated market-data snapshot. Public market data only —
this repository contains no holdings, positions or personal information._
