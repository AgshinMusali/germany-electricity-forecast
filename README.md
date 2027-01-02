# germany-electricity-forecast

This project forecasts Germany's daily electricity consumption.

The data comes from SMARD, Germany's official electricity market data platform, and covers daily consumption since 2015.

Electricity companies need tomorrow's consumption forecast so they can adjust power plant output accordingly.

## Features

- `lag1`, `lag7`: consumption yesterday and one week ago, because tomorrow is usually similar.
- `holiday`, `holiday_lag7`: share of German states on holiday (24 and 31 December count as 1), for that day and one week earlier. Factories and offices stop, so demand drops.
- `bridge`, `bridge_lag7`: a working day squeezed between a holiday and a weekend, when many people take leave.
- `prexmas`, `prexmas_lag7`: 20–23 December, the days before Christmas.

The `_lag7` columns tell the model that last week's value may have been unusual.

## Results

MAE = average daily error in GWh (lower is better).

| Model (validation 2025) | MAE |
|---|---|
| Baseline: yesterday (`lag1`) | 86.0 |
| Baseline: one week ago (`lag7`) | 55.2 |
| Linear regression + holiday share | 39.2 |
| Linear regression + bridge days | 37.2 |
| HistGradientBoosting | 35.0 |
| HistGradientBoosting + pre-Christmas (final) | 34.5 |

| Test 2026 (opened once) | MAE |
|---|---|
| Baseline: one week ago | 61.1 |
| Final model | 39.4 |

The test error is higher than the validation error. Features were chosen by looking at validation results, so the validation score may be optimistic. The cause of the gap has not been checked.

### LSTM experiment (validation only)

An LSTM with 32 units, using only the previous 30 days of consumption (no holiday features), reached a validation MAE of 31.9 GWh on 2025 (mean of 3 seeds: 32.0, 31.3, 32.5; std 0.6). HistGradientBoosting with holiday features reached 34.5 GWh (single seed).

This comparison covers one validation year only. The LSTM was not evaluated on the 2026 test set, so the test result (39.4 GWh) belongs to HistGradientBoosting.

## Limitations

- The model forecasts only one day ahead, because it needs yesterday's consumption.
- It has no information about weather, strikes, or political and economic changes, so it cannot anticipate sudden events.
- The 2026 test ends on 20 December. The last 11 days of the year were not tested, so the pre-Christmas features are largely unchecked on 2026.

Source: Bundesnetzagentur | SMARD.de (CC BY 4.0)

## Data split

- Train: 2015–2024. Validation: 2025. Test: 2026 (1 January – 20 December).
- The data is not shuffled: the model learns from the past and predicts the future, as in real life.
- The test set was opened only once, with the final model retrained on 2015–2025.


  


