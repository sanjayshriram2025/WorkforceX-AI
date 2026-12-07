# WorkforceX AI

## Intelligent Workforce Forecasting and Decision Intelligence

WorkforceX AI is an AI-powered workforce forecasting
and decision-support research prototype using real-world
healthcare staffing records.

## Project Highlights

- 5,335,422 original records
- 4,820,894 feature-engineered observations
- 20 forecasting input features
- Seven evaluated forecasting models
- Chronos-2 time-series foundation AI
- Hybrid XGBoost and Chronos-2 forecasting
- SHAP-based explainability
- Conformal uncertainty estimation
- Workforce allocation optimization
- Eight operational scenarios
- 24,800 facility-day simulations
- 68 successful automated software checks

## Architecture

Historical Staffing Data
-> Feature Engineering
-> XGBoost and Chronos-2
-> Hybrid Forecasting
-> Uncertainty Estimation
-> Workforce Optimization
-> Interactive Dashboard

## Final Test Results

December 2024 evaluation using 100 facilities
and 3,100 matched facility-day observations.

| Model | MAE | RMSE | WAPE (%) | R2 |
|---|---:|---:|---:|---:|
| Hybrid AI | 15.7579 | 24.3202 | 5.2260 | 0.9860 |
| Chronos-2 | 15.8451 | 24.3293 | 5.2549 | 0.9860 |
| XGBoost | 17.2754 | 29.1621 | 5.7293 | 0.9799 |
| Seasonal Naive | 22.7516 | 36.1177 | 7.5455 | 0.9692 |
| ANN | 25.8182 | 37.6110 | 8.5625 | 0.9666 |
| LSTM | 27.2618 | 40.4979 | 9.0412 | 0.9613 |
| Persistence Naive | 27.9562 | 44.1966 | 9.2715 | 0.9539 |

## Hybrid Forecasting

Hybrid prediction =
0.86 * Chronos-2 + 0.14 * XGBoost.

Weights were selected using September validation data.

## Simulated Business Impact

Uncertainty-aware workforce planning achieved:

- 81.08% reduction in uncovered historical staffing hours.
- 31 percentage-point improvement in facility-day coverage.
- 9.91% increase in simulated staffing expenditure.

## Interactive Dashboard

Open docs/index.html in a modern browser.

The dashboard supports historical forecast visualization,
model comparison, feature importance, uncertainty analysis,
interactive allocation and scenario evaluation.

## Dataset

CMS Payroll-Based Journal Daily Nurse Staffing,
calendar year 2024.

The original and feature-engineered datasets are maintained
separately from this repository.

## Research Limitations

- Forecasts estimate reported staffing hours, not independently
  established optimal staffing requirements.
- Final comparative evaluation uses 100 sampled facilities.
- Staffing costs and capacities are simulation assumptions.
- Shift equivalents are not individual employee assignments.
- SHAP explains the XGBoost component.
- Chronos-2 pretraining-data overlap is unverified.
- Conformal coverage guarantees cannot be assumed under
  temporal and facility-level dependencies.
- Hybrid improvement over Chronos-2 is marginal.
- Dashboard forecasts are precomputed.
- Browser acceptance testing remains pending.

## Reproducibility

Experiments were implemented in Kaggle.
See requirements.txt for captured dependency versions.

The original Kaggle notebook must be added to notebooks/
to preserve the complete experimental source code.

## Project Status

Research implementation: Completed.
Automated artifact and consistency checks: 68/68 passed.
Browser acceptance testing and public deployment: Pending.