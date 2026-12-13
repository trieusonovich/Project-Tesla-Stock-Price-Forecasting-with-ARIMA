# Tesla Stock Price Forecasting with ARIMA

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-ARIMA-informational)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A time series econometrics project that models Tesla's monthly closing price (2015-2025) with the Box-Jenkins ARIMA methodology, tests it out of sample against a naive random walk, and checks its 2026 forecast against what actually happened.

**Key findings**

- The price series is I(1). **ARIMA(4,1,0)** is selected by BIC and leaves white-noise residuals (Ljung-Box p = 0.35).
- In sample it looks accurate (MAPE 11.8%), but **out of sample (2024-2025) it is only about 3% better than a random walk** at one month ahead. On log prices, BIC picks the random walk itself.
- The 12-month forecast made in December 2025 (about 480 USD, flat) **overshot 2026**: Tesla closed between 311 and 436 USD from January to November. The random walk did better (MAPE 16% vs 25%). The actual price stayed inside the 95% interval in 8 of 11 months.
- Takeaway: ARIMA is a disciplined baseline and an uncertainty band for this stock, not a trading signal, which is what weak-form market efficiency predicts.

![2026 forecast vs actual](images/forecast_vs_actual_2026.png)

---

## Table of Contents

- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Author](#author)

---

## Dataset

| Property | Value |
|---|---|
| Series | Tesla (TSLA) monthly closing price, split-adjusted, USD |
| Estimation period | January 2015 - December 2025 (132 observations) |
| Evaluation data | Actual month-end closes January - November 2026 |
| Files | `data/Tesla_stock_data_for_10_years.xlsx`, `data/tesla_actual_2026.csv` |

The 2026 closes come from [StatMuse Money](https://www.statmuse.com/money/ask/tesla-monthly-closing-price-2026) and were cross-checked against daily closes on [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/). December 2026 was not complete at the time of writing and is left out.

| Mean | Median | Std. dev. | Min | Max | Skewness | Excess kurtosis |
|---|---|---|---|---|---|---|
| 140.25 | 83.69 | 132.96 | 12.34 | 456.56 | 0.57 | -0.95 |

![Price history](images/price_history.png)

## Methodology

1. **Exploratory analysis** - price chart, histogram, descriptive statistics.
2. **Time-trend regression (OLS)** - `Price = b0 + b1*t`, with Durbin-Watson and White's heteroskedasticity test.
3. **Stationarity** - ADF and KPSS tests on the level and on the first difference.
4. **Identification and selection** - ACF/PACF of the differenced series, then all ARIMA(p,1,q) with p, q = 0..4 compared on AIC and BIC.
5. **Diagnostics** - Ljung-Box test on residuals, in-sample MSE, MAE, MAPE.
6. **Out-of-sample test** - expanding-window, one-step-ahead forecasts for the 24 months of 2024-2025, against a random walk and against the same model on log prices.
7. **Forecast and reality check** - 12-month forecast for 2026 with standard errors and 95% intervals, compared with actual 2026 prices.

## Results

### Trend regression

| Metric | Value |
|---|---|
| Equation | `Price = -59.61 + 3.005*t` |
| R-squared | 0.748 |
| F-statistic | 384.91 (p = 1.1e-40) |
| Durbin-Watson | 0.216 |
| White test | TR² = 11.45, p = 0.003 |

Time explains 75% of the variation, but the residuals are strongly autocorrelated and heteroskedastic, so OLS inference is unreliable and a deterministic trend is the wrong model.

### Stationarity

| Series | ADF stat | ADF p-value | KPSS stat (5% crit. 0.463) | Conclusion |
|---|---|---|---|---|
| Price (level, constant + trend) | -2.18 | 0.503 | 2.26 (p < 0.01) | Non-stationary |
| First difference | -5.24 | 7.4e-06 | 0.14 (p > 0.10) | Stationary |

The series is integrated of order 1, so `d = 1`.

### Model selection

![ACF and PACF](images/acf_pacf.png)

| Model | Parameters | AIC | BIC |
|---|---|---|---|
| **ARIMA(4,1,0)** | 4 | 1263.4 | **1277.8** (lowest) |
| ARIMA(2,1,2) | 4 | 1263.6 | 1278.0 |
| ARIMA(0,1,0) (random walk) | 0 | 1275.4 | 1278.3 |
| ARIMA(4,1,4) | 8 | **1260.2** (lowest) | 1286.1 |
| ARIMA(3,1,4) | 7 | 1260.5 | 1283.5 |

AIC prefers larger models with an MA(4) part, but the gain is about 3 points for twice the parameters and some of them do not converge cleanly. BIC selects ARIMA(4,1,0). Full table: `results/model_selection.csv`.

```
dy_t = 0.108 dy_(t-1) - 0.135 dy_(t-2) - 0.212 dy_(t-3) + 0.262 dy_(t-4) + e_t
```

AR(3) and AR(4) are significant at 1%.

### Diagnostics and in-sample accuracy

| Metric | Value |
|---|---|
| Ljung-Box Q(12) | 8.89, p = 0.352 |
| MSE / RMSE | 834.3 / 28.9 USD |
| MAE | 16.88 USD |
| MAPE | 11.77% |

![Residuals](images/residuals.png)

No autocorrelation is left, but the error variance grows with the price level after 2020.

### Out-of-sample test, 2024-2025 (one month ahead, 24 forecasts)

| Model | MAE | RMSE | MAPE | MAE vs random walk |
|---|---|---|---|---|
| ARIMA(4,1,0) | 35.10 | 45.42 | 12.35% | 0.97 |
| ARIMA(4,1,0) on log prices | 36.23 | 46.39 | 12.85% | 1.00 |
| Random walk | 36.07 | 47.82 | 12.32% | 1.00 |

![Out-of-sample forecasts](images/out_of_sample.png)

The ARIMA model is only marginally better than "next month = this month", well within noise for 24 test points.

### 2026 forecast vs actual

| Month | Forecast | Std. error | 95% interval | Actual | Inside? |
|---|---|---|---|---|---|
| Jan 2026 | 481.93 | 28.89 | 425 - 539 | 430.41 | yes |
| Feb 2026 | 491.47 | 43.11 | 407 - 576 | 402.51 | no |
| Mar 2026 | 477.08 | 51.64 | 376 - 578 | 371.75 | no |
| Apr 2026 | 472.52 | 55.93 | 363 - 582 | 381.63 | yes |
| May 2026 | 480.39 | 62.61 | 358 - 603 | 435.79 | yes |
| Jun 2026 | 487.41 | 70.02 | 350 - 625 | 420.60 | yes |
| Jul 2026 | 484.30 | 76.72 | 334 - 635 | 311.21 | no |
| Aug 2026 | 480.15 | 81.56 | 320 - 640 | 367.95 | yes |
| Sep 2026 | 480.69 | 86.35 | 311 - 650 | 354.81 | yes |
| Oct 2026 | 483.81 | 91.33 | 305 - 663 | 399.81 | yes |
| Nov 2026 | 484.14 | 96.32 | 295 - 673 | 413.73 | yes |
| Dec 2026 | 482.55 | 100.71 | 285 - 680 | - | - |

| Jan - Nov 2026 | MAE | RMSE | MAPE |
|---|---|---|---|
| ARIMA(4,1,0) | 92.15 | 98.53 | 24.7% |
| Random walk (449.72 flat) | 59.70 | 69.43 | 16.3% |

The model extrapolated the late-2025 momentum; the price fell instead. The misses in February, March and July happen in sharp sell-offs, where an interval with constant volatility is too narrow.

## Repository Structure

```
├── Tesla_ARIMA_forecast.ipynb     # full analysis, runs top to bottom
├── data/
│   ├── Tesla_stock_data_for_10_years.xlsx   # monthly closes 2015-2025
│   └── tesla_actual_2026.csv               # actual closes Jan-Nov 2026
├── results/
│   ├── model_selection.csv        # AIC/BIC for all 25 candidate models
│   ├── out_of_sample_2024_2025.csv
│   └── forecast_2026.csv          # forecast, intervals, actual, random walk
├── images/                        # charts used in this README
├── docs/
│   └── Tesla_ARIMA_report_RU.pdf  # original written report (Russian, Gretl output)
└── requirements.txt
```

## How to Run

```bash
git clone https://github.com/trieusonovich/Project-Tesla-Stock-Price-Forecasting-with-ARIMA.git
cd Project-Tesla-Stock-Price-Forecasting-with-ARIMA
pip install -r requirements.txt
jupyter notebook Tesla_ARIMA_forecast.ipynb
```

The notebook uses relative paths and saves all charts to `images/` and tables to `results/`. Runtime is under a minute.

The original report in `docs/` was produced in Gretl; the notebook reproduces its regression, stationarity, White, Ljung-Box and forecast numbers. In-sample MAE and MAPE differ slightly (16.88 vs 17.38 USD, 11.77% vs 11.88%) because statsmodels and Gretl treat the first observation differently.

## Limitations and Next Steps

- **Univariate.** Uses only past prices; ignores deliveries, earnings, rates and news.
- **Constant volatility.** Residual variance clearly changes over time; a GARCH layer would give more realistic intervals.
- **Small out-of-sample set.** 24 monthly test points cannot separate models whose errors differ by 3%.
- **Next steps:** ARIMA-GARCH, ARIMAX with fundamental drivers, and a formal Diebold-Mariano test on a longer daily or weekly test set.

## Author

**Nguyen Dinh Trieu**

Economics (Analytical Economics and Econometrics)

trieu31072004@gmail.com
