<h1><picture><source media="(max-width: 640px)" srcset="../images/banner_jpm_qr_mobile.svg"><img src="../images/banner_jpm_qr.svg" width="100%" alt="J.P. Morgan Quantitative Research: Gas storage pricing and credit risk models Four Python models, R² of 0.955 on gas prices. Value of a gas storage contract, $: One cycle 6,200, Several dates 10,832, Short, 2024 12,120. Three sample contracts from my pricer."></picture></h1>

<a href="task1_nat_gas_analysis/nat_gas_price_estimator.py"><img src="../images/button_python_gas_prices.svg" height="42" alt="Gas prices (Python)"></a>
<a href="task2_storage_contract_pricing/gas_storage_pricer.py"><img src="../images/button_python_storage_contract.svg" height="42" alt="Storage contract (Python)"></a>
<a href="task3_credit_risk_modeling/loan_default_model.py"><img src="../images/button_python_loan_defaults.svg" height="42" alt="Loan defaults (Python)"></a>
<a href="task4_fico_rating_bucketing/fico_rating_map.py"><img src="../images/button_python_fico_groups.svg" height="42" alt="FICO groups (Python)"></a>
<a href="../README.md"><img src="../images/button_all.svg" height="42" alt="All 13 programs"></a>

This program is entirely in Python. Two scripts are about natural gas and two are about loans that may not be paid back.

The gas price has a clear season and grows by about $0.54 a year. For loans, the number of open credit lines is the strongest warning sign in my model.

<picture><source media="(max-width: 640px)" srcset="../images/chart_jpm_qr_mobile.svg"><img src="../images/chart_jpm_qr.svg" width="100%" alt="Default rate by FICO group. Loans that defaulted in each of my ten FICO groups, %. 1: 2.1; 2: 37.5*; 3: 1.7; 4: 5.8; 5: 9.8; 6: 16.3; 7: 24.4; 8: 33.7; 9: 46.2; 10: 66.1. Group 1 has the best scores. *Group 2 has only 8 loans, so its number means very little."></picture>

## What I did

<picture><source media="(max-width: 640px)" srcset="../images/task_jpm_qr_1_mobile.svg"><img src="../images/task_jpm_qr_1.svg" width="100%" alt="Task 1. Gas price forecast. A trend plus a monthly season, one year ahead. R² of 0.955."></picture>

<a href="task1_nat_gas_analysis/nat_gas_price_estimator.py"><img src="../images/button_view_python_python.svg" height="37" alt="Python: open"></a>
<a href="task1_nat_gas_analysis/Nat_Gas.csv"><img src="../images/button_view_notes_data.svg" height="37" alt="Data: open"></a>

<picture><source media="(max-width: 640px)" srcset="../images/task_jpm_qr_2_mobile.svg"><img src="../images/task_jpm_qr_2.svg" width="100%" alt="Task 2. Price a storage contract. Buys gas when it is cheap and sells when it is expensive, inside the limits of the tank."></picture>

<a href="task2_storage_contract_pricing/gas_storage_pricer.py"><img src="../images/button_view_python_python.svg" height="37" alt="Python: open"></a>

<picture><source media="(max-width: 640px)" srcset="../images/task_jpm_qr_3_mobile.svg"><img src="../images/task_jpm_qr_3.svg" width="100%" alt="Task 3. Model loan defaults. Probability of default and expected loss for each loan."></picture>

<a href="task3_credit_risk_modeling/loan_default_model.py"><img src="../images/button_view_python_python.svg" height="37" alt="Python: open"></a>
<a href="task3_credit_risk_modeling/Loan_Data.csv"><img src="../images/button_view_notes_data.svg" height="37" alt="Data: open"></a>

<picture><source media="(max-width: 640px)" srcset="../images/task_jpm_qr_4_mobile.svg"><img src="../images/task_jpm_qr_4.svg" width="100%" alt="Task 4. Group the FICO scores. Ten groups, with the borders chosen by the data."></picture>

<a href="task4_fico_rating_bucketing/fico_rating_map.py"><img src="../images/button_view_python_python.svg" height="37" alt="Python: open"></a>

## Charts

**Gas price: history, model and next year**

[<img src="task1_nat_gas_analysis/nat_gas_price_analysis.png" width="100%" alt="Gas prices from 2020 to 2024 with the fitted model and a forecast of one year">](task1_nat_gas_analysis/nat_gas_price_analysis.png)

**Storage: fill in summer, empty in winter**

[<img src="task2_storage_contract_pricing/storage_strategy_example.png" width="100%" alt="Example of a storage plan: gas goes in during summer and out from November to January">](task2_storage_contract_pricing/storage_strategy_example.png)

<details>
<summary><b>Two more charts and the formula</b></summary>
<br>

[<img src="task1_nat_gas_analysis/seasonal_pattern.png" width="100%" alt="Average gas price by month">](task1_nat_gas_analysis/seasonal_pattern.png)

[<img src="task4_fico_rating_bucketing/fico_distribution_with_boundaries.png" width="100%" alt="Distribution of the FICO scores with the borders of the ten groups">](task4_fico_rating_bucketing/fico_distribution_with_boundaries.png)

```
Expected loss = probability of default × (1 − 10% recovery) × amount still to be paid
```

</details>

## Notes

- The loan model fits this data almost perfectly, which is unusual. With real loans I would validate it again before using it.
- To run scripts 2, 3 and 4, first change the path of the CSV file at the top of the script. Script 2 needs PuLP version 2.
- These are exercises on sample data, not tools for real decisions.

**Skills:** Python, pandas, statsmodels, PuLP, regression, optimisation, credit risk<br>
**Done:** May 2026, on [The Forage](https://www.theforage.com/)

This is a practice case. The client story and the data come from the simulation, and it is not real work for J.P. Morgan.

---

<a href="../jpmorgan-investment-banking"><img src="../images/button_prev_jpm_ib.svg" height="42" alt="Previous: J.P. Morgan, banking"></a>
<a href="../README.md"><img src="../images/button_all.svg" height="42" alt="All 13 programs"></a>
<a href="../citi-finance"><img src="../images/button_next_citi_fin.svg" height="42" alt="Next: Citi, finance"></a>
