# The Forage virtual experiences: finance, consulting and risk portfolio

![programs: 13](https://img.shields.io/badge/programs-13-2ea44f?style=flat-square) ![firms: 8](https://img.shields.io/badge/firms-8-0969da?style=flat-square) ![tasks: 48](https://img.shields.io/badge/tasks-48-8250df?style=flat-square) ![completed: Apr-May 2026](https://img.shields.io/badge/completed-Apr--May_2026-57606a?style=flat-square) [![license: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE) ![content: simulated](https://img.shields.io/badge/content-simulated-d29922?style=flat-square)

This repository collects my work from 13 job simulations on The Forage, completed in April and May 2026 and previously kept as 13 separate repos. The programs come from JPMorgan, Goldman Sachs, Citi, Bank of America, Standard Chartered, BCG, KPMG and EY, and together they cover investment banking, quantitative research, credit and operational risk, corporate finance, strategy consulting, advisory work and forensic investigation. This page summarizes each program: what the case was, how I worked through it and what came out. Each summary ends with a link to the folder's own README, which has the full task-by-task write-up, the input files and the outputs. Every client, dataset and figure belongs to the simulation, so none of it is real client work and none of it should drive real decisions.

## About

This repository is a single home for 13 job simulations I completed on The Forage in April and May 2026. Each program put me in a junior role at a bank, consultancy or audit firm and gave me a case to work through in tasks, with templates, datasets and a brief for every step. I originally kept each one in its own repository and merged them here so the work can be read in one place.

Each program has its own folder with a README that walks through the tasks, the inputs I was given and what I produced. The deliverables are Excel models, Word documents, PowerPoint decks, PDFs and a few Python scripts. This page sits above those folders: read a summary here, then follow its link to the full write-up.

Everything in the case material is fictional or simulated, including the clients, datasets and figures. The work is a record of what I practiced and is not advice or real client work. Two folder names do not match their contents: `goldman-sachs-controllers` holds the Goldman Sachs PWM Operations program, and the Controllers budget exercise is in `goldman-sachs-operations`. I kept the original names so links to the old repositories still map across. The code and documents in this repository are released under the MIT license in `LICENSE`.

## Contents

Start with [About](#about) for context, then pick a program below. [Repository structure](#repository-structure) is at the end.

| Area | Program | Tasks |
|---|---|---|
| <img src="docs/assets/icons/investment-banking.svg" width="20" height="20" align="absmiddle"> Investment banking | [Bank of America Investment Banking](#bank-of-america-investment-banking) | 6 |
| | [Citi Investment Banking](#citi-investment-banking) | 4 |
| | [J.P. Morgan Investment Banking](#jp-morgan-investment-banking) | 4 |
| <img src="docs/assets/icons/quantitative-research.svg" width="20" height="20" align="absmiddle"> Quantitative research | [J.P. Morgan Quantitative Research](#jp-morgan-quantitative-research) | 4 |
| <img src="docs/assets/icons/corporate-finance.svg" width="20" height="20" align="absmiddle"> Corporate finance and operations | [Citi Finance](#citi-finance) | 4 |
| | [Citi Treasury and Trade Solutions](#citi-treasury-and-trade-solutions) | 4 |
| | [Goldman Sachs PWM Operations](#goldman-sachs-pwm-operations) | 2 |
| | [Goldman Sachs Operations](#goldman-sachs-operations) | 2 |
| <img src="docs/assets/icons/risk-and-credit.svg" width="20" height="20" align="absmiddle"> Risk and credit | [Goldman Sachs Risk](#goldman-sachs-risk) | 2 |
| | [Standard Chartered Credit Analyst](#standard-chartered-credit-analyst) | 2 |
| <img src="docs/assets/icons/consulting-and-advisory.svg" width="20" height="20" align="absmiddle"> Consulting and advisory | [BCG Strategy Consulting](#bcg-strategy-consulting) | 6 |
| | [KPMG Advisory](#kpmg-advisory) | 4 |
| <img src="docs/assets/icons/forensic-investigation.svg" width="20" height="20" align="absmiddle"> Forensic investigation | [EY Forensic and Integrity Services](#ey-forensic-and-integrity-services) | 4 |

## Bank of America Investment Banking

<img src="docs/assets/icons/investment-banking.svg" width="20" height="20" align="absmiddle"> ![firm: Bank of America](https://img.shields.io/badge/firm-Bank_of_America-E31837?style=flat-square) ![area: Investment banking](https://img.shields.io/badge/area-Investment_banking-57606a?style=flat-square) ![tasks: 6](https://img.shields.io/badge/tasks-6-8250df?style=flat-square)

The case puts me on a deal team supporting a managing director and a vice president at Bank of America. The client is Webflix, a fictional streaming company, and the question is whether Nintendo is the right acquisition to move it into interactive entertainment and deepen its presence in Asia-Pacific. The work follows a pitch from first analysis to the outreach call.

### Process

1. A SWOT analysis, focused on the threats section.
2. A financial summary of Webflix in Excel.
3. Screening of M&A targets and a recommendation.
4. A discounted cash flow valuation of Nintendo with a sensitivity table.
5. A two-page pitch presentation.
6. A voicemail script for reaching Nintendo's chief development officer.

### Results

The DCF gives Nintendo an implied enterprise value of $69.56 billion and an implied equity value of $78.71 billion, with a sensitivity range of $62 billion to $82 billion. The strategic argument rests on four points: a larger addressable market beyond passive streaming, a strong Japan and Asia-Pacific base, a mix of hardware, software and intellectual property, and franchises such as Mario, Pokémon and Zelda.

[![Full write-up: bofa-investment-banking/README.md](https://img.shields.io/badge/Full_write--up-bofa--investment--banking/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](bofa-investment-banking/README.md)

## Citi Investment Banking

<img src="docs/assets/icons/investment-banking.svg" width="20" height="20" align="absmiddle"> ![firm: Citi](https://img.shields.io/badge/firm-Citi-056DAE?style=flat-square) ![area: Investment banking](https://img.shields.io/badge/area-Investment_banking-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

The case asks for the workflow an analyst follows when a bank evaluates an acquisition target. The target is Best Buy (NYSE: BBY), and each task builds on the one before it, from a one-page profile to an investment thesis.

### Process

1. A target profile built on the provided template, covering company snapshot, enterprise value bridge, leadership and recent news. Best Buy was founded in 1966, runs 1,144 stores and has about $51.3 billion in revenue and $3.3 billion in EBITDA.
2. An income statement model with projections.
3. A trading comps sheet for Best Buy and seven peer retailers, using formulas for every multiple.
4. A summary of key findings drawn from the 92-page 2022 Investor Update, and an executive summary with the investment thesis.

### Results

Peers trade at a mean EV/EBITDA of 13.9x and a median of 11.5x, while Best Buy trades at about 5.75x, a discount of roughly 50%. The thesis ties a possible re-rating to the Totaltech membership program, omnichannel growth and operating leverage. Management's raised FY25 targets are $53.5 billion to $56.5 billion in revenue and a 6.3% to 6.8% non-GAAP operating margin.

[![Full write-up: citi-investment-banking/README.md](https://img.shields.io/badge/Full_write--up-citi--investment--banking/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](citi-investment-banking/README.md)

## J.P. Morgan Investment Banking

<img src="docs/assets/icons/investment-banking.svg" width="20" height="20" align="absmiddle"> ![firm: J.P. Morgan](https://img.shields.io/badge/firm-J.P._Morgan-5B4B3A?style=flat-square) ![area: Investment banking](https://img.shields.io/badge/area-Investment_banking-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

The scenario is a sell-side to buy-side advisory job. WorldWide Brewing Co. wants to acquire a Hong Kong beverage company, and I work as the analyst on J.P. Morgan's M&A team through the full deal sequence.

### Process

1. Screen five possible targets from call notes and a transcript, and email a recommendation to the client's CEO.
2. Summarize the chosen target and the auction process, including the timeline from NDAs to binding bids.
3. Build a DCF model and assess how a fire at the target affects value.
4. Revise the valuation after a competing bid appears and write the final investment recommendation.

### Results

Three of the five targets went forward: HappyHour Co., Spirit Bay and Bevy's Direct. Hipsters' Ale was dropped because its 30 independent shareholders make a deal too complex, and Brew Co. because its operations are declining and its public-company process adds time and cost. HappyHour Co. became the primary target because a 60% stake is available through its holding company.

| Metric | Preliminary | Revised |
|---|---|---|
| Enterprise value | $803mm | $738.5mm |
| Share price | 361c | 328.6c |
| Acquisition premium | 118.8% | 99.1% |
| Premium to the DownUnder floor ($650mm) | 23.5% | 13.6% |

![Preliminary offer, revised offer and DownUnder floor in enterprise value](docs/assets/jpm-valuation.png)

The recommendation is a binding offer at $738.5mm enterprise value. It reflects the fire's impact on earnings and still sits 13.6% above the competing bid.

[![Full write-up: jpmorgan-investment-banking/README.md](https://img.shields.io/badge/Full_write--up-jpmorgan--investment--banking/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](jpmorgan-investment-banking/README.md)

## J.P. Morgan Quantitative Research

<img src="docs/assets/icons/quantitative-research.svg" width="20" height="20" align="absmiddle"> ![firm: J.P. Morgan](https://img.shields.io/badge/firm-J.P._Morgan-5B4B3A?style=flat-square) ![area: Quantitative research](https://img.shields.io/badge/area-Quantitative_research-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

This program is the only one built in code. The four folders cover commodity pricing and credit modelling in Python, using the simulation's sample datasets.

### Process

1. Natural gas prices: a linear regression with a time trend and monthly seasonal dummies, extrapolated about one year forward.
2. Storage contract pricing: a linear program (PuLP) that picks injection and withdrawal volumes under capacity, rate and inventory constraints.
3. Credit risk: a logistic regression for probability of default, then expected loss as PD × (1 − recovery rate) × loan amount outstanding, with a 10% recovery rate.
4. FICO bucketing: dynamic programming that maximizes the binomial log-likelihood to place ten bucket boundaries.

### Results

The gas price model reaches an R² of about 0.95 and shows an upward trend of roughly $0.54 a year with clear winter and summer seasonality. The storage model values a single summer-to-winter cycle at about $6,200, a multi-date strategy at about $10,832 and a short-term 2024 cycle at about $12,120. In the FICO buckets the best rating has a 2.1% default rate and the worst 66.1%. The model fits the sample data very closely, which on real data would call for checks on overfitting and target leakage.

[![Full write-up: jpmorgan-quantitative-research/README.md](https://img.shields.io/badge/Full_write--up-jpmorgan--quantitative--research/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](jpmorgan-quantitative-research/README.md)

## Citi Finance

<img src="docs/assets/icons/corporate-finance.svg" width="20" height="20" align="absmiddle"> ![firm: Citi](https://img.shields.io/badge/firm-Citi-056DAE?style=flat-square) ![area: Corporate finance](https://img.shields.io/badge/area-Corporate_finance-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

Four work streams from a bank's finance function, each aimed at a different senior reader. The inputs are Excel worksheets, PDFs and draft slide packs, and the outputs are emails and decks.

### Process

1. Annual operating plan: compare 2021 actuals with 2022 estimates and summarize the key performance indicators for senior management.
2. RWA verification: recalculate risk-weighted assets and capital adequacy ratios for four reporting units against Basel III weights.
3. Omicron impact: use credit card spending data to judge whether the new variant would repeat the 2020 collapse.
4. Limits monitoring: track deposits and loans for three entities against early warning triggers and a management action trigger.

### Results

Group revenue rises from $17,017m to $18,006m (+6%), but net income falls from $3,200m to $2,500m (−21%) because cost of credit swings from −$500m to +$1,845m as the card portfolio grows.

All four units applied a 25% risk weight to card loans instead of 100%, which understates risk-weighted assets and overstates capital ratios. Units C and D fall below the 10.5% minimum once corrected. Unit D's reported figure of $200.23m cannot be reconciled with any valid method, against a recalculated $462.5m.

![Capital adequacy ratios before and after correcting the cards risk weight](docs/assets/citi-car.png)

On Omicron, the spending index fell to about 73 in the spring 2020 lockdown but was about 109 in November and December 2021, so consumers had adapted and a repeat of 2020 looked unlikely. In the liquidity analysis, Entity 2 breached its management action trigger in February 2023 with a surplus of −$13.2m, after cumulative loan growth of about 60% since January. That needs escalation to the CFO within 24 hours.

[![Full write-up: citi-finance/README.md](https://img.shields.io/badge/Full_write--up-citi--finance/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](citi-finance/README.md)

## Citi Treasury and Trade Solutions

<img src="docs/assets/icons/corporate-finance.svg" width="20" height="20" align="absmiddle"> ![firm: Citi](https://img.shields.io/badge/firm-Citi-056DAE?style=flat-square) ![area: Treasury and trade](https://img.shields.io/badge/area-Treasury_and_trade-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

The case follows one client, Joe, who runs a growing multi-location food franchise and has outgrown his expense management. Citi sees a chance to offer a commercial card, and the four tasks move from the first client conversation to leadership sign-off.

### Process

1. Client discovery: a questionnaire email covering spend volume, headcount, current banking relationships and growth plans.
2. Product concept: a four-slide pitch deck linking Joe's problems to card features.
3. Fee modelling: a formula-driven Excel model on a dataset of 5,000 transactions, with fee parameters that a colleague can change.
4. Leadership insights: a five-slide deck with three recommended next steps.

### Results

The data shows that a small number of clients account for a large share of spend, which is a concentration risk. Virtual card transactions are fewer but have a higher average value and a better fee yield, spend peaks in certain months, and Citi's foreign transaction pricing trails at least one competitor.

[![Full write-up: citi-services/README.md](https://img.shields.io/badge/Full_write--up-citi--services/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](citi-services/README.md)

## Goldman Sachs PWM Operations

<img src="docs/assets/icons/corporate-finance.svg" width="20" height="20" align="absmiddle"> ![firm: Goldman Sachs](https://img.shields.io/badge/firm-Goldman_Sachs-6E9BC5?style=flat-square) ![area: Operations](https://img.shields.io/badge/area-Operations-57606a?style=flat-square) ![tasks: 2](https://img.shields.io/badge/tasks-2-8250df?style=flat-square)

Two exercises from the role of an operations analyst in Private Wealth Management, focused on transactions, operational efficiency and client service. The folder is named `goldman-sachs-controllers`, but it holds this program.

### Process

1. Personal transaction plan: plan a $1,799 laptop purchase end to end, with a budget, an account accuracy review, transaction alerts, process improvements and automated payments.
2. Trade fail report: work through failed transactions for a client, decide which teams to involve, rate the risk and set mitigations and deadlines.

### Results

The transaction plan leaves a net position of $1,635, with 47 transactions verified at 100% accuracy and about $420 a year saved on subscriptions. The trade fail report covers three issues: a $700k buy held for funds, several buys worth over $5M stalled by compliance and approval holds, and a $2.2M sell waiting on documentation. It ends with a proposed Alternative Asset Transaction Protocol, with 72-hour liquidity forecasting, standard checklists for art and collectibles and fast-track lanes across Compliance, Treasury and Settlements.

[![Full write-up: goldman-sachs-controllers/README.md](https://img.shields.io/badge/Full_write--up-goldman--sachs--controllers/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](goldman-sachs-controllers/README.md)

## Goldman Sachs Operations

<img src="docs/assets/icons/corporate-finance.svg" width="20" height="20" align="absmiddle"> ![firm: Goldman Sachs](https://img.shields.io/badge/firm-Goldman_Sachs-6E9BC5?style=flat-square) ![area: Operations](https://img.shields.io/badge/area-Operations-57606a?style=flat-square) ![tasks: 2](https://img.shields.io/badge/tasks-2-8250df?style=flat-square)

This program covers two areas of the firm: the Controllers division, which owns budgeting and financial reporting, and Asset and Wealth Management, where fund valuation matters.

### Process

1. Semester budget: build a balanced personal budget from a blank income and expense template.
2. Fund NAV: calculate history-to-date amounts and per-unit values for a fund, unitized as (history-to-date ÷ 100,000 shares) × $10,000, then take total assets per unit less total liabilities per unit.

### Results

The budget balances at $15,450 of income and expenses. The fund has a NAV of $12,121 for Class A and $11,469 for Class C.

[![Full write-up: goldman-sachs-operations/README.md](https://img.shields.io/badge/Full_write--up-goldman--sachs--operations/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](goldman-sachs-operations/README.md)

## Goldman Sachs Risk

<img src="docs/assets/icons/risk-and-credit.svg" width="20" height="20" align="absmiddle"> ![firm: Goldman Sachs](https://img.shields.io/badge/firm-Goldman_Sachs-6E9BC5?style=flat-square) ![area: Risk](https://img.shields.io/badge/area-Risk-57606a?style=flat-square) ![tasks: 2](https://img.shields.io/badge/tasks-2-8250df?style=flat-square)

Risk identification and scoring, first on everyday situations and then on individual borrowers.

### Process

1. Daily-life risk register: list and categorize risks for a Monday exam, a weekend road trip and an on-campus event, using market, credit, operational, liquidity, model and enterprise risk, and add mitigations.
2. Credit risk assessment: score four borrower personas on income, credit score, savings, debt and late payments.

### Results

| Persona | Profile | Risk level |
|---|---|---|
| 1 | Entrepreneur, $280k income, 760 score, $450k savings, $150k debt | Low-Moderate |
| 2 | Professional, $180k income, 700 score, $120k savings, $100k debt | Moderate |
| 3 | IT consultant, $100k income, 660 score, $20k savings, $90k debt | High |
| 4 | Business owner, $150k income, 720 score, $80k savings, $200k debt | Moderate-High |

Savings and credit score carry the highest weights at 0.25 each. Small gains in savings or late-payment history can move a borrower from High to Moderate.

[![Full write-up: goldman-sachs-risk/README.md](https://img.shields.io/badge/Full_write--up-goldman--sachs--risk/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](goldman-sachs-risk/README.md)

## Standard Chartered Credit Analyst

<img src="docs/assets/icons/risk-and-credit.svg" width="20" height="20" align="absmiddle"> ![firm: Standard Chartered](https://img.shields.io/badge/firm-Standard_Chartered-0473EA?style=flat-square) ![area: Credit](https://img.shields.io/badge/area-Credit-57606a?style=flat-square) ![tasks: 2](https://img.shields.io/badge/tasks-2-8250df?style=flat-square)

A credit review of Green Solutions Manufacturing Ltd, a reusable cup and bottle maker, from financial statements to a short video summary.

### Process

1. Financial statement analysis for FY2022 and FY2023: profitability, liquidity, leverage and interest coverage ratios, a preliminary risk report and a longer narrative on financial health.
2. Industry analysis of the reusable consumer products sector, using public market reports, then scripts for a video summarizing both tasks at 10 seconds and at 2 minutes.

### Results

The deliverables are a ratio workbook, two written reports and three video scripts. The README does not state numeric ratio results, so see the reports in the folder for the findings.

[![Full write-up: standard-chartered-credit-analyst/README.md](https://img.shields.io/badge/Full_write--up-standard--chartered--credit--analyst/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](standard-chartered-credit-analyst/README.md)

## BCG Strategy Consulting

<img src="docs/assets/icons/consulting-and-advisory.svg" width="20" height="20" align="absmiddle"> ![firm: BCG](https://img.shields.io/badge/firm-BCG-29BA74?style=flat-square) ![area: Strategy consulting](https://img.shields.io/badge/area-Strategy_consulting-57606a?style=flat-square) ![tasks: 6](https://img.shields.io/badge/tasks-6-8250df?style=flat-square)

A full consulting engagement for BeyondTech, a fictional premium electronics maker. The question is whether it should offer installment financing on its flagship devices, and if so on what terms, for which customers and with what rollout.

### Process

1. Research and strategic messaging on market trends.
2. Financial benchmarking of competitors that already offer financing.
3. Design of a customer survey.
4. Analysis of the survey results from 450 consumers.
5. Mapping of internal stakeholders and their concerns.
6. An executive one-pager and a 12-month roadmap.

### Results

The recommendation is a 0% APR, 18 to 24 month plan on devices of $800 and up, aimed at buyers aged 25 to 44 with household income above $50,000.

| Evidence | Finding |
|---|---|
| Survey | 77% have used a similar plan, and 74% say it makes them more likely to buy premium tech |
| Top concern | Hidden fees, raised in 101 responses (22%) |
| Competitor Y | Mature 0% plans, with 6% to 9% annual sales and profit growth |
| Competitor Z | A profit dip during rollout, then net income up 18.1% and market share from 2% to 8% |
| Stakeholders | Sales, finance and marketing see upside, while technology and operations raise concerns that planning can manage |

The roadmap starts with a three-month pilot on two or three flagship products, then a full launch with A/B tests on term length and a bad debt target below 2%.

[![Full write-up: bcg-strategy-consulting/README.md](https://img.shields.io/badge/Full_write--up-bcg--strategy--consulting/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](bcg-strategy-consulting/README.md)

## KPMG Advisory

<img src="docs/assets/icons/consulting-and-advisory.svg" width="20" height="20" align="absmiddle"> ![firm: KPMG](https://img.shields.io/badge/firm-KPMG-00338D?style=flat-square) ![area: Advisory](https://img.shields.io/badge/area-Advisory-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

The client is Healthy Co, an urgent care network with 25 facilities, about 10,000 patients a month and 3,000 staff. Leadership has one problem: patients wait too long. The work follows the KPMG CREATE framework.

### Process

1. Understand operations and analyze 4,984 patient records.
2. Research leading practices for reducing waits.
3. Prepare a six-slide executive presentation.
4. Brainstorm initiatives, which produced 15 ideas.

### Results

| Measure | Value |
|---|---|
| Average total wait | 39.7 minutes, against a 20 to 25 minute industry benchmark |
| Peak wait | 48.3 minutes, in the noon slot |
| Nurse vitals variation | 35% across staff |
| Highest-cost doctor outlier | $1,482 extra per visit |
| Predictive staff scheduling | 15% shorter waits |
| Retraining, workflow changes and block scheduling | 28% shorter median wait |
| Estimated combined savings | $180,000 to $250,000 a year |

The deck includes a 90-day implementation roadmap. The 15 initiatives range from quick wins such as pre-arrival check-in and a fast-track lane to longer projects such as an AI triage chatbot.

[![Full write-up: kpmg-advisory/README.md](https://img.shields.io/badge/Full_write--up-kpmg--advisory/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](kpmg-advisory/README.md)

## EY Forensic and Integrity Services

<img src="docs/assets/icons/forensic-investigation.svg" width="20" height="20" align="absmiddle"> ![firm: EY](https://img.shields.io/badge/firm-EY-2E2E38?style=flat-square) ![area: Forensic investigation](https://img.shields.io/badge/area-Forensic_investigation-57606a?style=flat-square) ![tasks: 4](https://img.shields.io/badge/tasks-4-8250df?style=flat-square)

A fraud investigation at ABC Group, run from the role of a junior forensic analyst. It starts with an anonymous complaint and ends with a briefing for a team in another country.

### Process

1. Learn the fraud triangle and complete a forensic terminology crossword.
2. Break whistleblower complaints into specific allegations and investigative steps.
3. Analyze a suspect's lifestyle and spending against legitimate salary.
4. Examine the purchase order, invoice, credit note and fixed asset register, then write to EY China and prepare internal briefing materials.

### Results

The crossword was solved in full, and the complaint note extracted four key issues. The wealth analysis found six red flags, and the document review found four discrepancies. The main findings are:

- The supplier's invoice is dated before the purchase order it should follow.
- The invoice exceeds the agreed order value, and a partial credit note recovered only part of the overcharge.
- Assets were capitalized and began depreciating before delivery could have happened.
- Two whistleblowers with no apparent link both allege that the head of procurement received personal benefits from the supplier.
- The suspect's property, vehicle, travel and education spending does not match the legitimate salary, and its timing follows the contract award.

Together these tie the complaints, the lifestyle evidence and the documents into one case.

[![Full write-up: ey-forensic-and-integrity-services/README.md](https://img.shields.io/badge/Full_write--up-ey--forensic--and--integrity--services/README.md-0969da?style=flat-square&logo=readme&logoColor=white)](ey-forensic-and-integrity-services/README.md)

## Repository structure

```
.
├── README.md
├── LICENSE
├── docs/assets/                         charts used in this README
├── bcg-strategy-consulting/
├── bofa-investment-banking/
├── citi-finance/
├── citi-investment-banking/
├── citi-services/
├── ey-forensic-and-integrity-services/
├── goldman-sachs-controllers/           holds the Goldman Sachs PWM Operations program
├── goldman-sachs-operations/
├── goldman-sachs-risk/
├── jpmorgan-investment-banking/
├── jpmorgan-quantitative-research/
├── kpmg-advisory/
└── standard-chartered-credit-analyst/
```

Each folder's README was written for its original repo, so its file-tree diagram may show the old repo name as the root.
