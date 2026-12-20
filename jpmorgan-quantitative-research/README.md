# JPMorgan Chase Quantitative Research Job Simulation

> Solutions to the JPMorgan Chase Quantitative Research virtual experience (Forage): natural-gas price forecasting, commodity storage-contract pricing, credit-risk modelling, and FICO-score bucketing, implemented in Python.

## Table of contents

- [Overview](#overview)
- [Task 1: Natural gas price analysis](#task-1-natural-gas-price-analysis)
- [Task 2: Commodity storage contract pricing](#task-2-commodity-storage-contract-pricing)
- [Task 3 & 4: Credit risk analysis, PD model & expected loss](#task-3--4-credit-risk-analysis-pd-model--expected-loss)
- [Task 5: FICO score bucketing (optimal quantization)](#task-5-fico-score-bucketing-optimal-quantization)
- [Summary of visualizations](#summary-of-visualizations)
- [Conclusion](#conclusion)

Date: May 2026
Program: JPMorgan Quantitative Research Virtual Experience Program (Forage)

## Overview

This repository contains my solutions to all tasks in the JPMorgan Quantitative Research job simulation. The work is exploratory and educational, built on the simulation's sample datasets, not production systems.

Each task includes:

- Input data
- Python implementation
- Supporting visualizations
- A short, plain-language interpretation

Skills practised:

- Time-series modelling & seasonality
- Optimization-based contract pricing (linear programming)
- Credit-risk modelling (probability of default + expected loss)
- Discretization using dynamic programming

## Task 1: Natural gas price analysis

Folder: `task1_nat_gas_analysis/`

### Objective
Estimate natural-gas prices on a given date and extrapolate roughly one year forward.

### Approach
- Linear regression with a time trend + monthly seasonal dummies
- R² ≈ 0.95 on the sample data
- Captures an upward trend (~$0.54/year) and clear winter/summer seasonality

### Key visualizations
1. Price Trend + Extrapolation:

[![Main Price Trend + Extrapolation](task1_nat_gas_analysis/nat_gas_price_analysis.png)](task1_nat_gas_analysis/nat_gas_price_analysis.png)

2. Seasonal Pattern:

[![Seasonal Pattern](task1_nat_gas_analysis/seasonal_pattern.png)](task1_nat_gas_analysis/seasonal_pattern.png)

### Interpretation
Gives indicative reference prices that feed into the storage-contract pricing in Task 2.

## Task 2: Commodity storage contract pricing

Folder: `task2_storage_contract_pricing/`

### Objective
Build a prototype model to value a natural-gas storage contract.

### Approach
- Linear programming (PuLP) to choose injection & withdrawal volumes
- Objective: `Revenue − Purchase Costs − Storage Costs`
- Respects physical constraints (capacity, injection/withdrawal rates, zero start/end inventory)

### Key visualizations
Example Optimal Storage Strategy:

[![Example Optimal Storage Strategy](task2_storage_contract_pricing/storage_strategy_example.png)](task2_storage_contract_pricing/storage_strategy_example.png)

### Sample results (illustrative, on simulation data)
- Single summer→winter cycle: ~$6,200
- Multi-date strategy: ~$10,832
- Short-term 2024 cycle: ~$12,120

### Interpretation
A simple, constraint-aware way to produce an indicative contract value.

## Task 3 & 4: Credit risk analysis, PD model & expected loss

Folder: `task3_credit_risk_modeling/`

### Objective
Estimate a borrower's probability of default (PD) and compute expected loss for a loan.

### Approach
- Logistic regression (a standard PD modelling approach)
- Fit on the simulation's labelled loan dataset
- Indicative drivers in the sample data: number of outstanding credit lines (risk-increasing), years employed (protective), FICO score (protective)

> *Note:* the model fits the simulation's sample data very closely. On real data, separation this strong would warrant checks for overfitting and target leakage before any use, treated here as a learning exercise, not a validated model.

### Key visualizations
Default Rate by Credit Rating (illustrative):

[![Default Rate by Credit Rating](task3_credit_risk_modeling/default_rate_by_rating.png)](task3_credit_risk_modeling/default_rate_by_rating.png)

### Expected loss formula
```
EL = PD × (1 − recovery_rate) × loan_amount_outstanding
```
(Assumes a 10% recovery rate.)

### Interpretation
A function that takes loan features and returns an expected-loss estimate.

## Task 5: FICO score bucketing (optimal quantization)

Folder: `task4_fico_rating_bucketing/`

### Objective
Map FICO scores into 10 ordered buckets (1 = best, 10 = worst) for use as a model feature.

### Approach
- Dynamic programming to maximize the binomial log-likelihood
- Produces data-driven boundaries rather than arbitrary quantiles

### Example boundaries
`[408, 521, 553, 581, 612, 650, 697, 733, 753, 754]`

### Key visualizations
FICO Distribution with Bucket Boundaries:

[![FICO Distribution with Optimal Bucket Boundaries](task4_fico_rating_bucketing/fico_distribution_with_boundaries.png)](task4_fico_rating_bucketing/fico_distribution_with_boundaries.png)

### Sample performance
| Rating | Default Rate | Avg FICO |
| ---------- | ------------ | -------- |
| 10 (Worst) | 66.1% | 495 |
| 1 (Best) | 2.1% | 778 |

### Interpretation
An interpretable, monotonic feature that can feed a downstream credit model.

## Summary of visualizations

| Task | Plot | Description |
| ---- | --------------------------------------- | ----------------------------------------------- |
| 1 | `nat_gas_price_analysis.png` | Historical prices + model fit + 1-year forecast |
| 1 | `seasonal_pattern.png` | Average price by month (seasonality) |
| 2 | `storage_strategy_example.png` | Optimal injection/withdrawal cycle |
| 3 | `default_rate_by_rating.png` | Default risk across credit ratings |
| 4 | `fico_distribution_with_boundaries.png` | FICO histogram with bucket cuts |

## Conclusion

The simulation covers four quantitative research problems:

- Task 1: seasonal time-series forecasting
- Task 2: optimization-based storage-contract pricing
- Task 3/4: PD modelling with an expected-loss calculator
- Task 5: FICO bucketing via dynamic programming

The code is documented and reproducible. It is built on the simulation's sample data as a learning exercise, not validated production models.

Tools: Python · pandas · numpy · scikit-learn · statsmodels · PuLP · matplotlib

Completed as part of the JPMorgan Quantitative Research virtual experience (Forage), May 2026.
