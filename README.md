# German Electricity Demand Forecasting — Thursday-Anchored Weekly Median

Case study forecasting German electricity demand (OPSD, country code `DE`)
from January 2015 to October 2020. The final 104 weeks are held out and
forecast by five model families, all scored on the same target: the **weekly
median of the hourly load in GW, on weeks anchored to Thursday (`W-THU`)**.

## Why this data lens

- **Median, not mean.** A single public holiday or anomalous day drags a weekly
  mean; the median of ~168 hourly values summarises the typical hour and is
  insensitive to one-day distortions. The notebook also quantifies where the
  two lenses diverge most (spring holiday weeks) and what that means.
- **Thursday anchor.** Closing the week on Thursday keeps each Monday-Thursday
  working block inside one weekly bin instead of splitting working days across
  two bins.
- Weeks observing fewer than 152 of ~168 hours are dropped as partial
  boundary weeks.

## Data

- Load: [OPSD time series](https://data.open-power-system-data.org/time_series/),
  60-minute file (2020-10-06 release), column
  `DE_load_actual_entsoe_transparency`. Downloaded automatically if the CSV is
  not present next to the notebook.
- Temperature: Berlin daily mean 2-m temperature from the
  [Open-Meteo archive API](https://archive-api.open-meteo.com/v1/archive),
  cached to `berlin_daily_temperature.csv`, with a clearly labelled synthetic
  fallback for offline runs.

## How to run

1. `pip install -r requirements.txt` (Colab already ships most of it).
2. Open `KhadarBasha.ipynb` and Run All. The notebook runs top-to-bottom
   from a fresh kernel, uses relative paths only, and fixes every seed.
3. `FAST_GRID = False` (the default) runs the full SARIMA grid required by the
   brief — expect roughly 30-45 minutes for that chapter on a typical Colab
   runtime. Setting it to `True` narrows the grid for quick iteration only and
   is not valid for submission.

## Models

| Chapter | Model | Notes |
|---|---|---|
| 2 | Mean, Naive, Seasonal naive, Drift | 104-week benchmark horizon |
| 3 | SARIMA | full AIC grid p∈[0,6], d∈[0,2], q∈[0,6] × (1,1,1)₅₂, two-stage parallel search, residual diagnostics, 95% interval |
| 4 | SARIMAX | Berlin temperature (weekly mean, HDD base 17.0 °C, CDD base 21.5 °C); a *conditional* forecast, since observed temperature is not known at the origin |
| 5 | GradientBoosting (primary), ExtraTrees (secondary) | calendar + holiday + temperature features, lags 1/3/8/52, rolling 7/14; genuine recursive 104-week rollout |
| 6 | LSTM | hourly series, 168-hour look-back, sweep over units {32, 96} × dropout {0.2, 0.3} at lr 1.2e-3, free-run rollout aggregated back to the weekly-median lens |

## Evaluation

MAE, RMSE, MASE and Bias on the same 104-week hold-out for every model, with a
MASE ratio against the seasonal naive, festive-week and extreme-temperature
regime diagnostics, and a pre-2020 vs 2020 error split. The consolidated table
and master comparison figure are written to `outputs/`.

## Leakage control

- Lag and rolling features are built from history strictly before the target
  week; the temperature lag is shifted by one week.
- Tree-model forecasts are recursive: predictions, never hold-out actuals, are
  appended to the history.
- The LSTM scaler is fit on training hours only, and its two-year forecast is
  a free-run rollout seeded with the last training window.
- Same-week temperature in Chapters 4-5 is the one deliberate exception and is
  labelled a conditional forecast throughout.

## Outputs

Created at run time:

```
outputs/
├── figures/model_comparison_master.png
├── forecasts/weekly_forecasts.csv
└── metrics/model_scores.csv
```

## Files

```
KhadarBasha.ipynb                # the analysis notebook
README.md
requirements.txt
berlin_daily_temperature.csv       # cached exogenous temperature
time_series_60min_singleindex.csv  # OPSD data (auto-downloaded if absent)
```
