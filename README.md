# 🚖 Sweet Lift Taxi — Hourly Demand Forecasting

Forecasting how many taxi orders will arrive in the next hour at airports, so Sweet Lift Taxi can bring in more drivers ahead of peak demand.

## 🎯 Objective

Build a time-series model with **test RMSE ≤ 48** orders.

## 📁 Data

- 26,496 records at 10-minute intervals, March 1 – August 31, 2018 (no missing values, no duplicates)
- Resampled to **1-hour intervals** (4,416 hours; mean ≈ 84 orders/hour)
- Strong daily seasonality: demand peaks around midnight–2 a.m. and drops in the morning, with a gradual upward trend over the six months

## 🛠️ Approach

- Seasonal decomposition (`seasonal_decompose`, period = 24h)
- Features: calendar attributes (hour, day of week), **48 lags** (two full days) and a **24-hour rolling mean**
- Chronological 90/10 train/test split (no shuffling)
- Hyperparameter search with `TimeSeriesSplit` cross-validation (5 splits)
- Models compared: naive baseline (previous hour), Linear Regression, Random Forest, LightGBM

## 📈 Results (test set)

| Model | Test RMSE |
|---|---|
| Baseline (previous hour) | 58.92 |
| Linear Regression | 41.88 |
| Random Forest | 41.20 |
| **LightGBM (200 trees, lr 0.05, depth 5)** | **39.71** |

The LightGBM model beats the ≤ 48 quality target by a wide margin and clearly outperforms the naive baseline, making it suitable for planning driver allocation ahead of the overnight peak.

## 🧰 Technologies

Python · pandas · NumPy · scikit-learn · LightGBM · statsmodels · Matplotlib · Jupyter Notebook

## 👩‍💻 Author

**Andreia Medeiros Lima** — [GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-m-lima)
