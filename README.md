# Dataset

The raw Kaggle dataset is not included in this repository. Download **GlobalWeatherRepository.csv** from the [Global Weather Repository dataset page](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository).

Place the downloaded CSV in the **repository root** (the same level as `README.md`) before running the notebook locally. The notebook first checks for `GlobalWeatherRepository.csv` in its current working directory and otherwise attempts to use the public mirror URL embedded in the notebook.

The dataset file is excluded by `.gitignore`; do not commit a large raw data file unless you have a specific reason and permission to distribute it.
