# Hotel revenue forecasting: Los Angeles

Mini Challenge 2026 of the course *Time Series, Analytics and Forecasting* (SUPSI).
The notebook forecasts the daily hotel `Revenue` of one US city 1 to 7 days ahead, with data from 2013 to 2020.

## Pipeline

All in [`hotels_LA.ipynb`](hotels_LA.ipynb):

1. **City choice:** all 8 cities are compared with forecastability indicators. Los Angeles has the strongest weekly pattern and the lowest seasonal-naive error.
2. **Exploratory analysis:** time plot, calendar effects, correlations, ACF/PACF, MSTL decomposition.
3. **Transformations and stationarity:** log transform, ADF and KPSS tests.
4. **Rolling-origin CV:** 1 to 7 day forecasts. Models are selected on 2019, and 2020 (COVID) is used only as a stress test.
5. **Models:** naive baselines, ETS, ARIMA with last year's value as a regressor (`lag364`), and Ridge regression on a time embedding.
6. **Results:** model selection, residual check, outlier treatment (Hampel filter), forecasts with prediction intervals.

## Results

| | 2019 MAE | 2019 MAPE |
|---|---|---|
| Yearly seasonal naive (best baseline) | 82.6k USD | 6.5% |
| **ARIMA + lag364 (selected)** | **73.7k USD** | **5.9%** |

The selected model's error is about 4% at one day ahead. In 2020 every model that relies on last year fails after the COVID collapse, and ETS is the most robust.

## Run

```bash
pip install statsforecast
```

The notebook also uses `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels` and `scikit-learn`, which come with Anaconda.
Run it from the repo root, because it reads `Data/hotels.pk`. A full run takes about 35 seconds.

## Authors

Petar Hristov Neykov, Mattia Loi, Francesco Masolini
