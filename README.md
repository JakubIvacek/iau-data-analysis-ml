# IAU Project: Data Analysis and Machine Learning

Jupyter notebooks for a data analysis and machine learning assignment, delivered in three phases plus a time-series activity.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)

## What is this

The semester project for IAU (data analysis) at FIIT STU, worked on dataset 107 by Ivacek and Petrina (50% each). The notebooks are written in Slovak.

## Contents

| Notebook | Topic |
|---|---|
| `1Faza.ipynb` | Phase 1: data exploration. File and attribute analysis, descriptive statistics, pairwise dependencies, data cleaning and integration, outlier detection, and hypothesis formulation with statistical tests |
| `2Faza.ipynb` | Phase 2: data preprocessing. Scaling and transformation pipelines, feature selection |
| `3Faza.ipynb` | Phase 3: machine learning. A hand-written ID3 classifier, scikit-learn tree-based and non-tree models, hyperparameter tuning, ensembles, cross-validation, and a comparison of preprocessing strategies |
| `Activity.ipynb` | Netflix stock data (NFLX): EDA and an LSTM model forecasting the closing price from price and volume |

## Data

All data is in `data/`:

- `connections.csv`, `processes.csv`, `devices.csv`, `profiles.csv`: tab-separated device telemetry and profile tables, linked by `imei`. The `mwra` column is the classification label used in Phase 3.
- `NFLX.csv`: Netflix daily stock history (Open, High, Low, Close, Adj Close, Volume).

## Tools

pandas, NumPy, SciPy, statsmodels, seaborn and matplotlib for analysis; scikit-learn for preprocessing and classification; TensorFlow/Keras for the LSTM.

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install jupyter pandas numpy scipy statsmodels seaborn matplotlib scikit-learn tensorflow
jupyter notebook
```

Open a notebook from the repository root, so the relative `data/` paths resolve.

## Authors

Ivacek and Petrina, FIIT STU, IAU course.
