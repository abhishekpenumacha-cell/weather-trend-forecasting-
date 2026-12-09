# Model evaluation notes

This file collects the principal model comparison tables for quick reference. The notebook remains the source for the full analysis and saved outputs; the PDF report presents the main results and interpretation.

## Dodoma: one-day-ahead univariate models

| Model | Mean MAE (°C) | MAE standard deviation | Mean RMSE (°C) | Mean R² |
|---|---:|---:|---:|---:|
| Simple Ensemble | 1.317 | 0.298 | 1.742 | 0.089 |
| Gradient Boosting | 1.341 | 0.313 | 1.772 | 0.050 |
| Random Forest | 1.357 | 0.235 | 1.793 | 0.003 |
| Ridge Regression | 1.384 | 0.347 | 1.809 | 0.017 |
| Persistence Baseline | 1.445 | 0.476 | 1.978 | -0.139 |

## Dodoma: univariate and multivariate comparison

| Model | Mean MAE (°C) | MAE standard deviation | Mean RMSE (°C) | Mean R² |
|---|---:|---:|---:|---:|
| Multivariate Ensemble | 1.269 | 0.264 | 1.704 | 0.102 |
| Multivariate Random Forest | 1.313 | 0.205 | 1.778 | 0.005 |
| Univariate Ensemble | 1.317 | 0.298 | 1.742 | 0.089 |
| Univariate Gradient Boosting | 1.341 | 0.313 | 1.772 | 0.050 |
| Univariate Random Forest | 1.357 | 0.235 | 1.793 | 0.003 |
| Multivariate Gradient Boosting | 1.359 | 0.190 | 1.846 | -0.094 |
| Univariate Ridge Regression | 1.384 | 0.347 | 1.809 | 0.017 |
| Persistence Baseline | 1.445 | 0.476 | 1.978 | -0.139 |
| Multivariate Ridge Regression | 1.510 | 0.473 | 1.958 | -0.144 |

The multivariate ensemble has the lowest Dodoma MAE. The gain is small relative to fold-to-fold variation and should not be treated as conclusive.

## Eight-city evaluation

Metrics are averaged across the eight selected cities: Kabul, Dhaka, Luanda, Tirana, Buenos Aires, Santiago, Canberra and Ottawa.

| Model | Mean city MAE (°C) | Mean city RMSE (°C) | Mean city R² |
|---|---:|---:|---:|
| Persistence Baseline | 1.996 | 2.632 | 0.079 |
| Univariate Ridge Regression | 2.536 | 3.163 | -0.321 |
| Multivariate Ridge Regression | 2.856 | 3.732 | -1.146 |
| Multivariate Ensemble | 2.880 | 3.517 | -0.537 |
| Univariate Ensemble | 2.894 | 3.504 | -0.493 |
| Univariate Random Forest | 3.113 | 3.734 | -0.783 |
| Multivariate Random Forest | 3.119 | 3.740 | -0.826 |
| Multivariate Gradient Boosting | 3.285 | 3.938 | -1.018 |
| Univariate Gradient Boosting | 3.401 | 4.072 | -1.114 |

Persistence has the lowest average error across the eight cities. Most learned models have negative R² values in this evaluation.

### City-level multivariate ensemble versus persistence

| City | Multivariate ensemble MAE (°C) | Persistence MAE (°C) | Lower-error model |
|---|---:|---:|---|
| Buenos Aires | 2.785 | 2.709 | Persistence |
| Canberra | 3.643 | 2.731 | Persistence |
| Dhaka | 1.731 | 1.155 | Persistence |
| Kabul | 3.027 | 1.351 | Persistence |
| Luanda | 1.344 | 1.354 | Multivariate Ensemble |
| Ottawa | 4.502 | 2.750 | Persistence |
| Santiago | 2.597 | 2.082 | Persistence |
| Tirana | 3.415 | 1.833 | Persistence |

## Direct seven-day experiment

This experiment uses eight forecast start dates and separate models for each forecast horizon. Its pooled metrics should not be compared directly with the one-day-ahead tables.

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Univariate Gradient Boosting | 2.078 | 2.750 | -0.121 |
| Univariate Ensemble | 2.110 | 2.797 | -0.160 |
| Univariate Ridge Regression | 2.225 | 2.956 | -0.295 |
| Univariate Random Forest | 2.231 | 2.900 | -0.246 |
| Multivariate Random Forest | 2.242 | 2.898 | -0.245 |
| Multivariate Gradient Boosting | 2.242 | 3.047 | -0.376 |
| Persistence Baseline | 2.280 | 3.016 | -0.348 |
| Multivariate Ensemble | 2.349 | 3.100 | -0.424 |
| Multivariate Ridge Regression | 2.949 | 4.434 | -1.914 |

## Interpretation

The results depend on city and forecast setup. Learned models perform slightly better than persistence in the main Dodoma one-day experiment, but the difference is not conclusive. Persistence is the strongest average method in the eight-city evaluation. The recursive seven-day forecast is a demonstration only and was not backtested.
