# Goldman Sachs PWM Operations Virtual Experience

## Table of contents

- [Task 1: Personal transaction plan](#task-1-personal-transaction-plan)
  - [What you'll learn](#what-youll-learn)
  - [What you'll do](#what-youll-do)
  - [Scenario & deliverable](#scenario--deliverable)
- [Task 2: Trade fail report](#task-2-trade-fail-report)
  - [What you'll learn](#what-youll-learn-1)
  - [What you'll do](#what-youll-do-1)
  - [Scenario & deliverable](#scenario--deliverable-1)
- [Work results summary](#work-results-summary)
  - [Task 1: Personal transaction plan results](#task-1-personal-transaction-plan-results)
  - [Task 2: Trade fail report results](#task-2-trade-fail-report-results)
- [Repository structure & how to use](#repository-structure--how-to-use)

Role Simulated: Operations Analyst, Private Wealth Management
Program: Two-Part Virtual Experience (April 2026)
Focus: Transaction facilitation, operational efficiency, risk management, and client service in a global financial institution

## Task 1: Personal transaction plan

### What you'll learn
- Key concepts of wealth management operational support, transaction facilitation, and client service in a global financial institution
- Practical applications for operational efficiency in everyday situations such as managing personal transactions, understanding banking processes, business enablement and process improvements (including an overview of key technology such as BI tooling), and ensuring timely payments
- The structure and function of operations at Goldman Sachs and the breadth and depth of opportunities available at Goldman Sachs

### What you'll do
- Explore and learn about the role of an analyst in operations at Goldman Sachs
- Complete a reflective exercise to practice applying key operational management skills to daily life, such as managing personal transactions or planning a large purchase and making process improvements where necessary

### Scenario & deliverable
You plan a significant personal purchase (MacBook Pro 14" M4 Pro for professional financial modeling and client work, total $1,799 with AppleCare+ and accessories). You complete the full Personal Transaction Plan template covering transaction details, expense tracking, budgeting, banking reviews, transaction monitoring, process improvements, timely payments setup, and a reflective summary explicitly linked to GS PWM operations practices.

Input: `Task1_Personal_Transaction_Plan/Input/Personal_Transaction_Plan_Template.xlsx` (9-sheet template)

Output: `Task1_Personal_Transaction_Plan/Output/Personal_Transaction_Plan_Completed.xlsx`
- 3 income sources ($6,035 monthly net)
- 8 expense categories with formulas ($4,931.50 total)
- Cross-sheet budget net position ($1,635)
- Banking reconciliation (Chase Private Client accounts, 100% accuracy on 47 transactions)
- Custom transaction alerts and zero discrepancies
- Two business enablement improvements (Plaid automation + quarterly subscription audit saving $420/year)
- 4 automated payments with calendar reminders
- Formatting and a reflective summary that maps personal operations to institutional wealth management controls

## Task 2: Trade fail report

### What you'll learn
- Understand the roles of different business lines and divisions (e.g., Trading and Settlement, Asset Transfer and Authorization, Compliance) in the transaction process and their impact on operational efficiency and client satisfaction
- How to identify and analyze common issues in the monitoring, authentication, approval, and settlement of incoming and outgoing trades and asset transfers
- How to incorporate best practices in operational risk management and understand regulatory implications relevant to transactions

### What you'll do
- Analyze financial data in a report to spot issues that might delay access to funds for a time-sensitive purchase
- Identify which divisions or roles (e.g., Trading Desk, IT Department) to work with to resolve trade issues
- Identify potential risks in ultra-high net worth transactions and consult with a senior or knowledgeable person for guidance

### Scenario & deliverable
A UHNW client (Client A) is acquiring a Takashi Murakami painting, a time-sensitive, high-value purchase. The Financial Data Report shows multiple pending transactions with blockers (funds not available, compliance review, awaiting documentation, technical issues). You triage the issues, engage the right internal teams, assess risks, and produce a Trade Fail Report.

Inputs:
- `Task2_Trade_Fail_Report/Input/Financial_Data_Report.xlsx` (10 transactions, TXN001 to TXN010, with status notes highlighting delays)
- `Task2_Trade_Fail_Report/Input/Trade_Fail_Report_Template.docx` (7-section corporate template)

Output: `Task2_Trade_Fail_Report/Output/Trade_Fail_Report_Completed.docx`
- 3 prioritized issues (TXN008 liquidity gap, multiple compliance/approval holds on $5M+ buys, TXN010 $2.2M documentation block)
- Actions taken (Treasury bridge financing, expedited art KYC/provenance dossier, Settlements T+0 override)
- Teams involved (Treasury + Trading Desk | Compliance + Legal | Settlements + Client Advisory)
- Risk assessment (High: deal failure/reputational damage; Medium: liquidity/audit exposure)
- Mitigation strategies with SLAs (4-hour doc confirmation, daily 8 AM liquidity calls, 48-hour Firm Risk escalation)
- Senior colleague guidance (Elena Voss, SVP PWM Operations, CRM logging + post-resolution portfolio review)
- Strategic recommendation (new "Time-Sensitive Alternative Asset Transaction Protocol" with 72h forecasting and fast-track lanes)

## Work results summary

### Task 1: Personal transaction plan results

| Category | Key Deliverable | Quantified Outcome | GS PWM Relevance |
|---------------------------|----------------------------------------------|---------------------------------------------|-------------------------------------------|
| Expense Tracking & Budget | 3 income sources + 8 expenses + formulas | Net Position = $1,635 | Client budgeting & liquidity planning |
| Banking Processes | Full account review + accuracy check | 47 transactions verified, 100% accuracy | Reconciliation & exception handling |
| Transaction Monitoring | Custom alerts + zero discrepancies | 2 real-time rules implemented | Daily dashboard monitoring |
| Business Enablement | 2 process improvements | Plaid automation + $420/yr subscription savings | Efficiency & continuous improvement |
| Timely Payments | 4 automated payments + reminders | Rent, Apple Card, Verizon, Equinox | Payment automation & client SLAs |
| Reflection | Lessons mapped to institutional ops | Reconciliation, audit trails, scalability | Role empathy & best-practice transfer |

### Task 2: Trade fail report results

| Issue # | Issue Description | Teams Engaged | Risk Level | Key Mitigation & SLA | Outcome / Recommendation |
|---------|--------------------------------------------|--------------------------------|------------|------------------------------------------|-------------------------------------------|
| 1 | TXN008 $700k Buy: "Funds not available" | Treasury + Trading Desk | High | Bridge financing collateralized by settled positions; daily 8 AM liquidity calls | Temporary credit secured; painting payment protected |
| 2 | Multiple buys stalled (TXN001/003/006, $5M+), compliance/approval/funding holds | Compliance + Risk + Legal | High | Expedited art KYC/provenance dossier + conditional waiver; 48-hr Firm Risk escalation | Priority review granted; acquisition window preserved |
| 3 | TXN010 $2.2M Sell, "Awaiting documentation" | Settlements + Client Advisory | Medium | 4-hour doc confirmation SLA + T+0 override | Documentation received; funds credited next day |

Senior Guidance Received: Elena Voss (SVP, PWM Operations), "Document everything in CRM and offer a post-resolution portfolio review to strengthen the client relationship."

Strategic Output: New Alternative Asset Transaction Protocol (72-hour liquidity forecasting, standardized art/collectibles checklists, dedicated fast-track lanes across Compliance/Treasury/Settlements).

## Repository structure & how to use

```
gs-pwm-operations-virtual-experience/
├── README.md (this file: full program and results tables)
├── docs/
│   └── GS_PWM_Operations_Virtual_Experience_Summary.docx (executive one-pager)
├── Task1_Personal_Transaction_Plan/
│   ├── Input/  (blank template)
│   └── Output/ (completed plan with formulas & reflection)
└── Task2_Trade_Fail_Report/
    ├── Input/  (transaction data + template)
    └── Output/ (completed Trade Fail Report)
```

Suggested order:
1. Read this README for context and results tables.
2. Open the Summary Document in `docs/` for a quick visual overview.
3. Review Task 1 Output Excel (formulas, automation, GS-linked reflection).
4. Review Task 2 Input data → then compare to the completed Trade Fail Report.
5. Use the quantified outcomes and senior guidance notes for interview stories or Superday prep.

Educational Simulation Only:
This repository is an independent learning project. All client names, transaction IDs, amounts, and scenarios are fictional and created solely for educational purposes. Not affiliated with or endorsed by The Goldman Sachs Group, Inc.

"Operational excellence is not about avoiding problems, it's about identifying them early, escalating effectively, and building systems that prevent recurrence." (PWM Operations philosophy)
