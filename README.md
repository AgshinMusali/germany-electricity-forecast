# germany-electricity-forecast

This project forecasts Germany's daily electricity consumption.

The data comes from SMARD, Germany's official electricity market data platform, and covers daily consumption since 2015.

Electricity companies need tomorrow's consumption forecast so they can adjust power plant output accordingly.

Source: Bundesnetzagentur | SMARD.de (CC BY 4.0)

## Data split

- Train: 2015–2024. Validation: 2025. Test: 2026 (1 January – 20 December).
- The data is not shuffled: the model learns from the past and predicts the future, as in real life.
- The test set was opened only once, with the final model retrained on 2015–2025.
  
