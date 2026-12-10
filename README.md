# COVID-19 Historical Analysis & Time-Series Forecasting

A retrospective study and short-term forecasting benchmark using the archived Johns Hopkins University CSSE dataset (`2020-01-22` to `2023-03-09`).

## What It Does
* **Cleans & Reshapes Data:** Unpivots wide CSVs (`pandas.melt()`), aggregates subnational rows by country without double-counting, and clips negative daily revision anomalies (`171` case and `199` death records).
* **Tracks Trends:** Computes backward-looking 7-day rolling averages and standard deviations to smooth weekend reporting dips without future data leakage.
* **Benchmarks Models:** Evaluates `ARIMA(1, 1, 1)` against Naive and 7-Day Rolling baselines on a strict 7–14 day chronological holdout.

## Model Results (Holdout Window)

| Model | MAE | RMSE | sMAPE | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Naive Baseline** | `44,631.22` | `59,645.92` | `98.76%` | Lowest raw error; sensitive to single-day noise |
| **7-Day Rolling Mean** | `72,940.58` | `81,891.70` | `95.83%` | Smooths weekly cycles; lags sharp turns |
| **ARIMA(1, 1, 1)** | `63,239.12` | `72,042.02` | `91.06%` | Best percentage accuracy; captures autocorrelation |

## Key Takeaway
Univariate time-series models capture historical autocorrelation rather than causal transmission. Use them alongside testing rates, hospital capacity, and domain judgment—never as standalone policy triggers.
