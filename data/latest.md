# Market data snapshot

**Generated:** 2027-01-02T02:37:40+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 22 / 22

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 337.33 | 345.62 | 336.27 | 314.07 | +7.41% | 0.62x | falling | rising | +0.0942 |
| **AMZN** | 270.02 | 258.90 | 257.71 | 252.12 | +7.10% | 0.63x | rising | rising | +0.1373 |
| **BLK** | 1,104.59 | 1,147.17 | 1,126.65 | 1,081.11 | +2.17% | 0.76x | rising | rising | +0.0837 |
| **BRK.B** | 587.01 | 571.11 | 540.01 | 513.36 | +14.35% | 0.76x | rising | rising | +0.1313 |
| **CAT** | 567.74 | 589.50 | 698.84 | 781.14 | -27.32% | 0.55x | falling | falling | -0.0331 |
| **FOX** | 65.56 | 60.78 | 59.56 | 56.80 | +15.42% | 2.83x 🔺 | falling | falling | -0.1713 |
| **GOOGL** | 281.25 | 287.92 | 315.98 | 333.48 | -15.66% | 0.68x | falling | rising | +0.0637 |
| **META** | 703.13 | 649.17 | 654.33 | 631.45 | +11.35% | 0.76x | rising | falling | -0.0692 |
| **MSFT** | 457.31 | 489.88 | 498.30 | 451.71 | +1.24% | 0.60x | rising | falling | -0.0388 |
| **MU** | 680.03 | 760.76 | 872.56 | 815.55 | -16.62% | 0.86x | falling | rising | +0.0973 |
| **NVDA** | 134.85 | 160.98 | 191.95 | 197.19 | -31.62% | 0.73x | falling | rising | +0.0888 |
| **O** | 57.68 | 58.62 | 58.53 | 60.61 | -4.83% | 0.73x | falling | falling | -0.2351 |
| **PLTR** | 210.54 | 181.89 | 182.62 | 160.05 | +31.55% | 0.63x | rising | rising | +0.1810 |
| **QQQ** | 662.52 | 669.08 | 697.85 | 690.01 | -3.98% | 0.82x | rising | rising | +0.1358 |
| **SCHD** | 34.52 | 35.02 | 34.52 | 33.24 | +3.84% | 1.09x | falling | falling | -0.0761 |
| **SMH** | 431.04 | 468.41 | 523.15 | 530.31 | -18.72% | 0.76x | falling | rising | +0.1623 |
| **SPY** | 723.41 | 735.76 | 752.02 | 738.34 | -2.02% | 1.37x | rising | rising | +0.1031 |
| **TSLA** | 389.99 | 384.74 | 372.93 | 378.75 | +2.97% | 0.68x | falling | rising | +0.0368 |
| **UNH** | 350.10 | 371.90 | 379.70 | 377.28 | -7.20% | 0.62x | falling | falling | -0.1834 |
| **VNQ** | 94.81 | 95.28 | 94.65 | 95.21 | -0.42% | 0.90x | rising | falling | -0.0294 |
| **XLK** | 162.99 | 167.42 | 178.65 | 174.24 | -6.46% | 0.79x | rising | rising | +0.1212 |
| **XLU** | 42.62 | 43.28 | 42.61 | 43.93 | -2.98% | 0.54x | falling | falling | -0.1269 |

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
