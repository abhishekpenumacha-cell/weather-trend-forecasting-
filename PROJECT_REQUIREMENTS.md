# Project Requirements

## 1. Project overview

- **Name:** Weather Trend Forecasting (Global Weather Repository analysis)
- **Background:** Technical assessment set by PM Accelerator. Candidates analyse the Kaggle *Global Weather Repository* dataset and forecast weather trends.
- **Track:** Basic, with several Advanced-track items included (see section 4).
- **Purpose:** Show data cleaning, exploratory analysis and a forecasting model evaluated with several metrics, with `last_updated` as the time index.
- **Problem addressed:** Can past daily weather readings forecast the next day's temperature better than a simple baseline?

## 2. Problem statement

Temperature changes slowly from one day to the next, so yesterday's reading tells you a lot about today's. Past temperatures and other recent readings (humidity, wind, pressure, cloud) can therefore be used to look for short-term patterns. The difficulty is that a good forecasting model has to beat the obvious rule "tomorrow equals today" (persistence). The project tests whether it can.

## 3. Objectives

1. Clean the raw data (placeholder values, inconsistent labels, impossible readings, missing values, scaling).
2. Explore temperature, precipitation and their relationships.
3. Build and validate forecasting models using only past information.
4. Compare every model with the persistence baseline using MAE, RMSE and R².
5. Check whether one city's result holds in eight other cities.
6. Explain which features the models rely on.

## 4. Scope

**Covered:** global EDA across 213 locations; time-series forecasting for Dodoma, Tanzania; a robustness check in eight further cities; one-day-ahead validation; a seven-day experiment; feature importance; latitude-zone and continent comparisons.

**Advanced-track items included:** multiple models and an ensemble; feature importance by permutation, SHAP and impurity; air-quality correlations (Pearson only); spatial, country-level, latitude-zone and continent comparisons; per-city outlier flagging (partial, no separate anomaly analysis); monthly seasonal pattern (limited by the eight-month record).

**Not covered:** a dedicated anomaly-detection analysis, a long-term climate analysis; hyperparameter tuning; deep-learning or classical statistical models (ARIMA, Prophet); forecasts for more than one city at a time.

**Geographic coverage:** EDA uses all locations. Forecasting uses nine cities.

**Forecasting scope:** one-day-ahead validation, plus direct 1-to-7-day experiments from eight start dates and a recursive seven-day demonstration for Dodoma.

**Analytical limits:** about eight months of data; mostly capital cities; one reading per city per day.

## 5. Dataset requirements

| Item | Detail |
|---|---|
| Name | Global Weather Repository (`GlobalWeatherRepository.csv`) |
| Source | Kaggle, `nelgiriyewithana/global-weather-repository` |
| Download | https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository |
| Structure | 49,111 rows × 41 columns before cleaning. 49,072 rows after |
| Locations | 260 before cleaning, 213 after (39 removed, 8 merged into existing cities by correcting country names) |
| Date range | 16 May 2024 to 24 January 2025 |
| Reporting rhythm | Close to one reading per day per location (212 of 213 locations) |
| Target | `temperature_celsius` |
| Time index | `last_updated` |
| Columns used for modelling | `temperature_celsius`, `humidity`, `wind_kph`, `pressure_mb`, `precip_mm`, `cloud`, `visibility_km`, `uv_index`, `gust_kph` |

**Quality issues found and handled:**
- `-9999` placeholders in carbon monoxide and sulphur dioxide (2 cells)
- 20 non-English or inconsistent country labels (22 rows)
- Locations with fewer than 10 records, some mis-geocoded
- Five wind speeds above 120 kph, up to 2,963 kph
- Imperial-unit columns that duplicate metric ones (7 columns)
- Variables on very different scales

There were no missing values and no duplicate rows in the raw file.

## 6. Functional requirements

| Capability | What the notebook does |
|---|---|
| Data loading | Reads a local CSV, else a public copy |
| Preprocessing | Nine logged steps, summarised in an issues table |
| Exploratory analysis | Tables and plots for temperature, humidity, correlations, air quality, precipitation, monthly pattern, geography |
| Feature engineering | Lags, rolling statistics, calendar features, previous-day weather variables |
| Model training | Ridge, Random Forest, Gradient Boosting, simple ensemble |
| Model evaluation | Five-fold walk-forward validation with MAE, RMSE, R² |
| Feature importance | Permutation (last fold and five folds), SHAP, impurity importance |
| Multi-city evaluation | Eight cities, same models and folds |
| Forecasting experiments | Direct 1-to-7-day backtest and recursive seven-day forecast |
| Visualization | 21 figures saved in `reports/figures/` |

## 7. Non-functional requirements

- **Reproducibility:** fixed random seeds, a documented data source, notebook runs top to bottom.
- **Readability:** markdown explanation before and after each step.
- **Maintainability:** feature-building code is repeated in several cells. It works, and refactoring was out of scope.
- **Computation:** runs on a laptop or free Colab. The seven-day experiment is the slowest part.
- **Documentation:** README, this file, methodology and evaluation notes, PDF report.
- **Data integrity:** raw copy kept (`raw = df.copy()`), every change logged, the evaluation uses only observed temperatures.

## 8. Technical requirements

Python 3 in Jupyter or Google Colab. External packages: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`, `shap`, `ipython` and `notebook`. Versions were not recorded.

## 9. Modelling requirements

Implemented: persistence baseline; Ridge Regression (with `StandardScaler`, alpha 1.0); Random Forest (300 trees, max depth 4, min leaf 3); Gradient Boosting (150 trees, learning rate 0.03, depth 2); unweighted ensemble of those three. No other models were built.

## 10. Evaluation requirements

- **MAE:** mean absolute error in °C. The main comparison metric.
- **RMSE:** like MAE but penalises large misses more.
- **R²:** share of variance explained, measured against the test block's own mean. It can be negative.
- **Chronological evaluation:** `TimeSeriesSplit` with five expanding-window folds. No shuffling.
- **City-level evaluation:** metrics are averaged over folds for each city, then over cities.
- **Model comparison:** every model is compared with persistence on the same rows.

## 11. Explainability requirements

Implemented: permutation importance on the multivariate ensemble (last fold, and across five folds); SHAP for the multivariate Random Forest on the last fold; impurity importance for Gradient Boosting. SHAP was not run for Ridge, Gradient Boosting or the ensemble.

## 12. Limitations

- Short history; later folds test seasons not seen in training.
- Small test blocks, so metrics, R² especially, vary a lot.
- One reading per day, not a daily mean.
- Hyperparameters not tuned. Model choice made on the reporting folds.
- The recursive seven-day forecast was not backtested.
- Related features (lags, rolling means) make permutation importance unreliable.

## 13. Future improvements (proposed, not done)

A year or more of data; seasonal models; rolling-window training; a backtest of recursive forecasting; hyperparameter tuning; a dedicated anomaly-detection analysis; and a Spearman check of the air-quality correlations.
