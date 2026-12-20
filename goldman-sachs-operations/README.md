# Goldman Sachs Operations Virtual Experience Program

## Table of contents

- [Overview](#overview)
- [Task 1: Controllers division, semester budget exercise](#task-1-controllers-division-semester-budget-exercise)
  - [What you'll learn](#what-youll-learn)
  - [What you'll do](#what-youll-do)
  - [Deliverables](#deliverables)
- [Task 2: Asset & wealth management, fund NAV calculation](#task-2-asset--wealth-management-fund-nav-calculation)
  - [What you'll learn](#what-youll-learn-1)
  - [What you'll do](#what-youll-do-1)
  - [Deliverables](#deliverables-1)
- [Repository structure](#repository-structure)
- [How to use this repository](#how-to-use-this-repository)
- [Author](#author)

## Overview
This repository contains the deliverables from the Goldman Sachs Operations Virtual Experience Program, focusing on two key areas within the firm:

- Part 1, Controllers division: financial management, budgeting and the role of Controllers in regulatory compliance and risk management.
- Part 2, Asset and Wealth Management (AWM): Net Asset Value (NAV) calculation, financial reporting accuracy and fund valuation.

The program simulates tasks that analysts perform at Goldman Sachs. It stresses attention to detail and accurate financial reporting.

## Task 1: Controllers division, semester budget exercise

### What you'll learn
- The structure and key functions of Controllers at Goldman Sachs
- Key concepts, definitions, and regulatory frameworks (e.g., financial reporting standards, compliance requirements)
- Practical applications for financial analysts in personal and professional contexts

### What you'll do
- Develop an understanding of the Analyst role within Controllers
- Apply key financial management skills (budgeting, expense tracking, resource allocation) to everyday life as a student
- Create a balanced personal semester budget, mirroring the financial oversight performed by Controllers

### Deliverables
- Input: `task1/input/Task 1_Semester Budget.xlsx`, a blank template with income and expense categories for one semester
- Output: `task1/output/My_Semester_Budget.xlsx`, a balanced budget with $15,450 of total income equal to total expenses, including:
  - Detailed income sources (salary, parents, loans, scholarships, grants, savings)
  - Categorized expenses (Home & School, Transportation, Daily Living, Entertainment, Health)
  - Formulas for automatic totals and variance tracking
  - Planning notes for ongoing expense monitoring using apps like Mint or YNAB
  - Formatting: blue input text, currency formatting and the Aptos Narrow font

Skills used: financial planning, variance analysis, formula-driven spreadsheets and personal resource allocation. These carry over to Controller work such as budget versus actual reporting and regulatory compliance.

## Task 2: Asset & wealth management, fund NAV calculation

### What you'll learn
- Analytical skills for calculating Net Asset Value (NAV) for funds
- Why accurate reporting and valuation matter within Asset and Wealth Management (AWM)
- Regulatory and compliance considerations in fund valuation

### What you'll do
- Analyze provided financial data for the West Street Fund (Class A and Class C shares)
- Calculate History-to-Date amounts and Per-Unit (NAV) values
- Compute Total Assets, Total Liabilities and Net Asset Value, checking accuracy along the way
- Apply the unitization method used for investor reporting ($10,000 benchmark commitment)

### Deliverables
- Input: `task2/input/West Street Fund Data (11.7).xlsx`, raw fund data with opening balances and quarter-to-date activity for contributions, distributions, management fees and net income
- Output: `task2/output/West_Street_Fund_Data_Completed.xlsx`, the completed workbook, with:
  - History-to-Date formulas (Opening + QTD)
  - Unitized Per-Unit values using formula: `(History-to-Date / 100,000 shares) × $10,000`
  - Total Assets = Contributions Per Unit + Net Income Per Unit
  - Total Liabilities = Distributions Per Unit - Management Fees Paid Per Unit
  - NAV (Net Asset Value) = Total Assets Per Unit minus Total Liabilities Per Unit
    - Class A NAV: $12,121
    - Class C NAV: $11,469
  - 24 Excel formulas, all live and error-free
  - Formatting that follows Goldman Sachs modeling conventions

Skills used: NAV computation, fund accounting, data validation and formula-based financial modeling, all central to AWM valuation and reporting.

## Repository structure
```
Goldman_Sachs_Virtual_Experience/
├── README.md
├── docs/
│   └── Goldman_Sachs_Virtual_Experience_Summary.docx
├── task1/
│   ├── input/
│   │   └── Task 1_Semester Budget.xlsx
│   └── output/
│       └── My_Semester_Budget.xlsx
└── task2/
    ├── input/
    │   └── West Street Fund Data (11.7).xlsx
    └── output/
        └── West_Street_Fund_Data_Completed.xlsx
```

## How to use this repository
1. Clone or download the repository.
2. Review the README for context on each task.
3. Open the input files to understand the starting data/templates.
4. Examine the output files to see completed work with formulas and results.
5. Open the summary document in `docs/` for a consolidated report.
6. (Optional) Re-run calculations in Excel to verify formulas update dynamically.

## Author
Completed as part of Goldman Sachs Operations Virtual Experience Program, April 2026

Note: This is a simulated educational exercise. All data and calculations are for learning purposes only.
