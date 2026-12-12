# Market data snapshot

**Generated:** 2026-12-12T11:51:07+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 23 / 24

> ⚠️ **Failed:** ROKU

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 338.65 | 345.97 | 334.07 | 308.96 | +9.61% | 0.93x | falling | falling | -0.1173 |
| **AMD** | 420.28 | 511.69 | 511.67 | 445.81 | -5.73% | 0.87x | falling | falling | -0.0131 |
| **AMZN** | 252.39 | 256.49 | 256.34 | 248.63 | +1.51% | 0.86x | falling | falling | -0.0977 |
| **BLK** | 1,087.12 | 1,141.66 | 1,125.43 | 1,073.27 | +1.29% | 1.12x | falling | falling | -0.3444 |
| **BRK.B** | 560.72 | 555.70 | 531.42 | 507.83 | +10.41% | 1.03x | falling | falling | -0.1642 |
| **CAT** | 530.00 | 645.84 | 735.14 | 790.50 | -32.95% | 1.14x | falling | falling | -0.2424 |
| **GOOGL** | 268.85 | 305.07 | 324.46 | 335.03 | -19.75% | 1.42x | falling | falling | -0.0935 |
| **INTC** | 54.65 | 74.28 | 87.39 | 88.33 | -38.13% | 0.69x | falling | rising | +0.1301 |
| **META** | 687.34 | 654.50 | 638.55 | 627.43 | +9.55% | 1.15x | rising | rising | +0.0010 |
| **MSFT** | 439.91 | 511.04 | 498.02 | 448.63 | -1.94% | 1.00x | falling | falling | -0.2072 |
| **MU** | 756.75 | 818.99 | 886.67 | 792.68 | -4.53% | 1.34x | falling | rising | +0.0781 |
| **NVDA** | 127.53 | 184.84 | 201.31 | 200.23 | -36.31% | 1.52x 🔺 | falling | falling | -0.0890 |
| **O** | 58.79 | 57.56 | 59.19 | 61.03 | -3.67% | 0.71x | rising | falling | -0.1398 |
| **PLTR** | 179.83 | 181.10 | 174.79 | 156.85 | +14.65% | 0.65x | falling | falling | -0.0313 |
| **QQQ** | 640.57 | 688.70 | 702.18 | 686.11 | -6.64% | 1.29x | falling | falling | -0.0373 |
| ROKU | ERROR | | | | | | | | |
| **SCHD** | 34.02 | 34.83 | 34.44 | 33.05 | +2.94% | 1.32x | falling | falling | -0.2553 |
| **SMH** | 427.03 | 506.41 | 537.63 | 527.15 | -18.99% | 1.22x | falling | falling | -0.0131 |
| **SPY** | 705.29 | 748.92 | 756.00 | 735.34 | -4.09% | 1.29x | falling | falling | -0.1140 |
| **TSLA** | 349.17 | 382.03 | 364.30 | 379.81 | -8.07% | 0.82x | falling | rising | +0.0615 |
| **UNH** | 341.69 | 382.46 | 388.62 | 373.38 | -8.49% | 1.40x | falling | falling | -0.1520 |
| **VNQ** | 94.86 | 93.82 | 95.06 | 95.07 | -0.22% | 0.80x | rising | falling | -0.0244 |
| **XLK** | 156.07 | 175.48 | 180.68 | 172.65 | -9.60% | 1.29x | falling | falling | -0.0540 |
| **XLU** | 41.81 | 42.87 | 42.84 | 44.19 | -5.39% | 1.10x | falling | falling | -0.0611 |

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
