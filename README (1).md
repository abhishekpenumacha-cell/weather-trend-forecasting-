# Weather Trend Forecasting

**PM Accelerator technical assessment — Basic track with additional advanced analyses**

This project uses the Kaggle *Global Weather Repository* to examine weather patterns and test whether past observations can forecast next-day temperature more accurately than a simple persistence baseline (predicting the next reading as the latest observed temperature).

The main forecasting experiment uses Dodoma, Tanzania. The same one-day-ahead evaluation is repeated across eight additional cities. The notebook also contains broader exploratory analysis across 213 cleaned locations.

## PM Accelerator mission

> By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders. This is the PM Accelerator motto, as we grant aspiring and experienced PMs what they need most – Access. We introduce you to industry leaders, surround you with the right PM ecosystem, and discover the new world of AI product management skills.

## Project overview

The analysis covers data cleaning, exploratory analysis, feature engineering, forecasting, model comparison and feature importance. The main question is whether machine-learning models can improve on persistence when predicting the next day's temperature.

The central result is mixed. In Dodoma, the multivariate ensemble has the lowest one-day-ahead MAE (1.269 °C), slightly below persistence (1.445 °C). The gap is small relative to variation between validation folds. Across eight other cities, persistence performs best on average, with a mean city MAE of 1.996 °C.

## Dataset

- **Source:** [Kaggle — Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)
- **Raw size:** 49,111 rows and 41 columns.
- **After cleaning:** 49,072 rows, 213 locations and 185 countries.
- **Observation period:** 16 May 2024 to 24 January 2025.
- **Target:** `temperature_celsius`.
- **Time field:** `last_updated`.
- **Frequency:** approximately one reading per city per day. These are point-in-time readings, not daily mean temperatures.

The raw CSV is not included. See [`data/README.md`](data/README.md) for download and placement instructions.

## What the project covers

### Data cleaning and preprocessing

- Replaced `-9999` placeholders and handled missing values created during cleaning.
- Standardised inconsistent country labels.
- Removed locations with fewer than 10 records and corrected country labels that allowed some locations to be retained.
- Treated implausible wind readings above 120 kph as missing.
- Flagged outliers by location using a robust z-score based on the median and median absolute deviation; flagged rows were retained.
- Dropped imperial-unit columns that duplicated metric measurements.
- Added `RobustScaler` copies for scale comparison; the forecasting models use the original feature values, with Ridge features standardised in its modelling pipeline.

### Exploratory data analysis

The notebook examines temperature, humidity, correlations, air quality, precipitation, monthly patterns and geography. It also includes latitude-zone and continent comparisons. These analyses are descriptive: the short observation period does not support long-term climate conclusions.

### Feature engineering

- Temperature lags: 1, 2, 3 and 7 days.
- Previous-day-only rolling mean and standard deviation features.
- Month and day-of-week features.
- Previous-day humidity, wind, pressure, precipitation, cloud, visibility, UV index and gust values for the multivariate feature set.

### Forecasting models

- Persistence baseline.
- Ridge Regression.
- Random Forest.
- Gradient Boosting.
- Unweighted ensemble of the three machine-learning models.

The notebook evaluates univariate and multivariate feature sets. It uses five-fold expanding-window validation through `TimeSeriesSplit`, without shuffling.

### Model evaluation

The models are compared using MAE, RMSE and R². MAE is the main comparison metric and is measured in degrees Celsius. The full comparison tables are in [`docs/MODEL_EVALUATION.md`](docs/MODEL_EVALUATION.md).

**Eight-city average — the main robustness result:**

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

Persistence has the lowest average MAE across the eight cities. Most learned models have negative R² values in this evaluation. This result is reported directly rather than presenting the machine-learning models as a general forecasting improvement.

### Feature importance

The project uses permutation importance (including a five-fold summary), SHAP for the multivariate Random Forest, and impurity-based importance for Gradient Boosting. Yesterday's temperature ranks highly across the methods. The ordering of the other features is less stable, partly because lag and rolling features are related.

### Seven-day experiments

The notebook includes a direct seven-day experiment using eight start dates and a recursive seven-day demonstration for Dodoma. The recursive forecast is nearly flat and was not backtested, so it is presented as a method demonstration rather than a usable forecast.

## Key findings

- The persistence baseline is the strongest average model across the eight-city evaluation.
- In Dodoma, the multivariate ensemble has a lower MAE than persistence, but the difference is small compared with fold-to-fold variation.
- Additional weather variables help some models and hurt others; multivariate Ridge performs worse than univariate Ridge in Dodoma.
- The direct seven-day experiment produces different rankings from the one-day evaluation and is based on only eight forecast start dates.
- The short history and small test blocks limit how confidently the results can be generalised.

## Limitations

- The dataset covers about eight months, not multiple years.
- Each city's daily value is a single reading rather than a daily average.
- The sample is dominated by capital cities.
- Validation test blocks are relatively small; R² is particularly sensitive to this.
- Hyperparameters were not tuned.
- The recursive seven-day forecast was not backtested.
- The feature-importance methods can be affected by correlated lag and rolling features.
- Outliers are flagged, but there is no separate anomaly-detection model or dedicated anomaly analysis.
- Air-quality relationships use Pearson correlation; a rank-based Spearman check was not run.

**Report coverage note:** the notebook contains a continent-level comparison in its later EDA section. The supplied PDF report predates that notebook addition and still lists continent comparison as not included. The notebook is the source for that additional analysis.

## Repository structure

```text
Weather_Trend_Forecasting/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   └── weather_trend_forecasting.ipynb
├── reports/
│   ├── weather_forecasting_report.pdf
│   └── figures/
│       ├── 01_top_15_warmest_locations.png
│       ├── ...
│       └── 21_last_fold_actual_vs_predicted_and_errors.png
└── docs/
    ├── PROJECT_REQUIREMENTS.md
    └── MODEL_EVALUATION.md
```

The 21 standalone chart images in `reports/figures/` are extracted from the supplied PDF report. The same charts also appear in the PDF and notebook outputs.

## How to run the notebook

1. Install Python 3.
2. Download `GlobalWeatherRepository.csv` from Kaggle and place it in the repository root. The notebook can also attempt to load a public mirror if the local file is absent.
3. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter from the repository root:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/weather_trend_forecasting.ipynb` and run the cells from top to bottom.

The notebook uses fixed random seeds where applicable. Package versions were not recorded in the original working environment, so dependencies are listed without version pins.

## Project files

- [Technical report](reports/weather_forecasting_report.pdf)
- [Project requirements](docs/PROJECT_REQUIREMENTS.md)
- [Model evaluation notes](docs/MODEL_EVALUATION.md)
- [Dataset instructions](data/README.md)

## Conclusion

A simple persistence baseline beat most of the machine-learning models in the multi-city test. The Dodoma results show a small improvement from the ensemble, but that gain does not carry over to the eight-city evaluation. With this dataset's limited history and one reading per day, the results do not support a broad claim that the tested machine-learning models improve next-day temperature forecasting.
