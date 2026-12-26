# Market data snapshot

**Generated:** 2026-12-26T15:38:40+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 22 / 22

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 345.67 | 345.69 | 335.07 | 312.31 | +10.68% | 0.30x | falling | rising | +0.1266 |
| **AMZN** | 274.21 | 257.70 | 257.79 | 250.89 | +9.30% | 0.35x | rising | rising | +0.1654 |
| **BLK** | 1,142.03 | 1,147.20 | 1,126.88 | 1,077.38 | +6.00% | 0.31x | rising | falling | -0.0361 |
| **BRK.B** | 587.84 | 566.53 | 537.38 | 511.40 | +14.95% | 0.26x | rising | rising | +0.0409 |
| **CAT** | 588.78 | 601.61 | 709.80 | 783.56 | -24.86% | 0.27x | rising | falling | -0.0567 |
| **FOX** | 66.17 | 60.15 | 59.13 | 56.53 | +17.05% | 0.71x | rising | rising | +0.0451 |
| **GOOGL** | 292.91 | 292.62 | 318.91 | 333.90 | -12.28% | 0.43x | rising | rising | +0.1329 |
| **META** | 736.89 | 648.90 | 649.40 | 629.67 | +17.03% | 0.29x | rising | falling | -0.0369 |
| **MSFT** | 466.63 | 495.65 | 499.78 | 450.47 | +3.59% | 0.29x | rising | falling | -0.0832 |
| **MU** | 760.19 | 776.24 | 879.33 | 810.04 | -6.15% | 0.50x | falling | rising | +0.1864 |
| **NVDA** | 141.83 | 167.21 | 195.21 | 198.07 | -28.39% | 0.61x | rising | rising | +0.1420 |
| **O** | 59.93 | 58.36 | 58.66 | 60.72 | -1.30% | 0.27x | falling | falling | -0.2306 |
| **PLTR** | 208.16 | 180.58 | 180.85 | 158.92 | +30.99% | 0.29x | rising | rising | +0.1778 |
| **QQQ** | 680.84 | 672.84 | 699.75 | 688.55 | -1.12% | 0.44x | rising | rising | +0.2299 |
| **SCHD** | 34.82 | 34.99 | 34.48 | 33.17 | +4.99% | 0.61x | falling | falling | -0.1498 |
| **SMH** | 448.65 | 477.00 | 528.44 | 529.32 | -15.24% | 0.50x | rising | rising | +0.2438 |
| **SPY** | 740.23 | 738.61 | 753.59 | 737.04 | +0.43% | 0.59x | rising | rising | +0.1769 |
| **TSLA** | 393.52 | 382.97 | 370.45 | 378.92 | +3.85% | 0.38x | rising | rising | +0.1545 |
| **UNH** | 350.35 | 376.41 | 381.94 | 375.90 | -6.80% | 0.36x | falling | falling | -0.0806 |
| **VNQ** | 98.04 | 94.87 | 94.71 | 95.13 | +3.06% | 0.30x | rising | rising | +0.0534 |
| **XLK** | 167.56 | 169.06 | 179.48 | 173.70 | -3.53% | 0.35x | rising | rising | +0.2031 |
| **XLU** | 43.69 | 43.16 | 42.62 | 44.00 | -0.71% | 0.26x | rising | falling | -0.0010 |

## Validation vs Twelve Data's own OBV / AD endpoints

Absolute levels are expected to differ (both are cumulative from an arbitrary
start). Only DIRECTION must agree. A mismatch means something is wrong.

- **AAPL** — ✅ pass
  - `obv`: ours **falling** vs theirs **falling**
  - `ad`: ours **rising** vs theirs **rising**
- **QQQ** — ✅ pass
  - `obv`: ours **rising** vs theirs **rising**
  - `ad`: ours **rising** vs theirs **rising**

---

_Automated market-data snapshot. Public market data only —
this repository contains no holdings, positions or personal information._
