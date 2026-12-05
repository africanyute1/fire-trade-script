# Market data snapshot

**Generated:** 2026-12-05T03:34:10+00:00  
**Source:** Twelve Data API via GitHub Actions  
**Tickers OK:** 24 / 24

| Ticker | Price | 50d MA | 100d MA | 200d MA | vs 200d | Vol vs 20wk | OBV 20d | A/D 20d | CMF(20) |
|---|---|---|---|---|---|---|---|---|---|
| **AAPL** | 345.87 | 344.70 | 333.19 | 307.03 | +12.65% | 0.76x | falling | falling | -0.0684 |
| **AMD** | 451.14 | 530.90 | 516.51 | 440.37 | +2.45% | 1.25x | rising | rising | +0.0712 |
| **AMZN** | 254.52 | 255.80 | 255.99 | 247.47 | +2.85% | 0.89x | falling | falling | -0.1900 |
| **BLK** | 1,144.70 | 1,136.89 | 1,122.64 | 1,072.48 | +6.73% | 0.89x | falling | falling | -0.2987 |
| **BRK.B** | 581.95 | 548.90 | 527.47 | 506.00 | +15.01% | 0.87x | rising | rising | +0.0355 |
| **CAT** | 586.44 | 672.70 | 751.52 | 795.71 | -26.30% | 0.98x | rising | falling | -0.1008 |
| **GOOGL** | 285.39 | 311.35 | 327.93 | 335.84 | -15.02% | 0.91x | falling | falling | -0.1549 |
| **INTC** | 58.51 | 80.66 | 89.60 | 88.08 | -33.57% | 0.94x | falling | rising | +0.1346 |
| **META** | 625.70 | 661.66 | 637.83 | 627.15 | -0.23% | 0.71x | falling | falling | -0.1072 |
| **MSFT** | 450.00 | 516.74 | 495.13 | 447.12 | +0.64% | 1.04x | falling | falling | -0.2666 |
| **MU** | 727.08 | 855.29 | 896.16 | 785.49 | -7.44% | 1.11x | falling | rising | +0.0821 |
| **NVDA** | 138.81 | 194.71 | 205.17 | 201.77 | -31.21% | 2.00x 🔺 | falling | rising | +0.0060 |
| **O** | 60.25 | 57.13 | 59.50 | 61.21 | -1.57% | 0.85x | rising | falling | -0.0197 |
| **PLTR** | 177.92 | 181.70 | 172.26 | 155.62 | +14.33% | 0.50x | rising | falling | -0.0042 |
| **QQQ** | 654.41 | 698.30 | 705.09 | 685.23 | -4.50% | 1.26x | falling | falling | -0.0278 |
| **ROKU** | 160.52 | 155.39 | 150.86 | 129.38 | +24.07% | 0.00x | rising | rising | +0.0356 |
| **SCHD** | 35.71 | 34.62 | 34.34 | 32.96 | +8.33% | 0.97x | falling | falling | -0.0005 |
| **SMH** | 440.79 | 524.77 | 544.95 | 526.97 | -16.35% | 1.12x | falling | rising | +0.0078 |
| **SPY** | 728.08 | 753.89 | 757.52 | 734.65 | -0.89% | 1.14x | falling | falling | -0.0725 |
| **TSLA** | 410.65 | 382.28 | 365.45 | 381.15 | +7.74% | 0.84x | rising | rising | +0.1567 |
| **UNH** | 362.16 | 384.34 | 392.33 | 371.62 | -2.55% | 1.05x | falling | rising | +0.0199 |
| **VNQ** | 96.64 | 93.28 | 95.27 | 95.06 | +1.66% | 0.91x | falling | rising | +0.0749 |
| **XLK** | 160.81 | 179.29 | 181.69 | 172.23 | -6.63% | 1.41x | falling | falling | -0.0434 |
| **XLU** | 44.41 | 42.49 | 42.94 | 44.28 | +0.28% | 0.77x | rising | rising | +0.1384 |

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
