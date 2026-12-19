# Market data snapshot

**Generated:** 2026-12-19T14:58:01+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 22 / 22

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 337.76 | 345.49 | 333.91 | 310.65 | +8.73% | 3.20x 🔺 | falling | rising | +0.1010 |
| **AMZN** | 264.38 | 256.59 | 257.57 | 249.71 | +5.88% | 2.10x 🔺 | rising | rising | +0.0081 |
| **BLK** | 1,106.31 | 1,143.16 | 1,126.27 | 1,074.00 | +3.01% | 3.05x 🔺 | rising | falling | -0.1374 |
| **BRK.B** | 576.17 | 561.43 | 534.54 | 509.64 | +13.05% | 5.13x 🔺 | rising | rising | +0.0452 |
| **CAT** | 571.11 | 617.42 | 719.80 | 785.95 | -27.34% | 1.98x 🔺 | rising | falling | -0.1422 |
| **FOX** | 61.15 | 59.41 | 58.62 | 56.30 | +8.62% | 4.00x 🔺 | rising | falling | -0.0206 |
| **GOOGL** | 282.49 | 297.49 | 321.69 | 334.19 | -15.47% | 1.87x 🔺 | falling | rising | +0.1053 |
| **META** | 712.46 | 649.70 | 642.92 | 628.06 | +13.44% | 1.01x | rising | rising | +0.0023 |
| **MSFT** | 452.15 | 501.83 | 500.30 | 449.39 | +0.61% | 2.31x 🔺 | falling | falling | -0.1344 |
| **MU** | 806.37 | 791.85 | 882.47 | 802.42 | +0.49% | 2.17x 🔺 | falling | rising | +0.1243 |
| **NVDA** | 141.22 | 174.14 | 197.77 | 198.93 | -29.01% | 2.00x 🔺 | falling | rising | +0.0837 |
| **O** | 58.14 | 58.02 | 58.85 | 60.83 | -4.43% | 1.68x 🔺 | rising | falling | -0.1942 |
| **PLTR** | 204.26 | 180.56 | 177.90 | 157.86 | +29.40% | 1.49x | rising | rising | +0.1330 |
| **QQQ** | 677.90 | 678.13 | 700.65 | 687.14 | -1.34% | 1.50x 🔺 | rising | rising | +0.0938 |
| **SCHD** | 34.19 | 34.90 | 34.45 | 33.10 | +3.30% | 1.20x | falling | falling | -0.1691 |
| **SMH** | 470.61 | 487.74 | 532.34 | 528.14 | -10.89% | 1.08x | falling | rising | +0.0992 |
| **SPY** | 727.39 | 742.00 | 754.42 | 735.88 | -1.15% | 2.09x 🔺 | rising | rising | +0.0580 |
| **TSLA** | 393.33 | 381.61 | 367.44 | 379.07 | +3.76% | 1.56x 🔺 | rising | rising | +0.1496 |
| **UNH** | 347.28 | 379.24 | 384.63 | 374.65 | -7.31% | 1.49x | rising | rising | +0.0070 |
| **VNQ** | 95.96 | 94.41 | 94.81 | 95.07 | +0.94% | 1.18x | rising | rising | +0.0381 |
| **XLK** | 168.27 | 171.35 | 179.97 | 173.14 | -2.82% | 1.40x | falling | rising | +0.0729 |
| **XLU** | 42.97 | 43.04 | 42.67 | 44.07 | -2.49% | 0.93x | rising | falling | -0.0120 |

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
