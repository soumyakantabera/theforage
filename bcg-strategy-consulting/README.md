# BCG Strategy Consulting Virtual Experience: BeyondTech Installment Financing

> Portfolio Note: This is an educational simulation of a full BCG-style strategy engagement for a fictional company, BeyondTech. All data, financials, survey responses, and stakeholder profiles are synthetic or provided by The Forage exercise. This project is a technical demonstration for portfolio purposes and does not represent a real client engagement, production system, or live recommendation.

## Table of contents

1. [Project overview](#project-overview)
2. [Executive summary & final recommendation](#executive-summary--final-recommendation)
3. [Task 1: Research & strategic messaging](#task-1-research--strategic-messaging)
4. [Task 2: Competitor financial benchmarking](#task-2-competitor-financial-benchmarking)
5. [Task 3: Customer survey design](#task-3-customer-survey-design)
6. [Task 4: Survey data analysis](#task-4-survey-data-analysis)
7. [Task 5: Stakeholder mapping](#task-5-stakeholder-mapping)
8. [Task 6: Executive one-pager & roadmap](#task-6-executive-one-pager--roadmap)
9. [Conclusion](#conclusion)
10. [Skills used](#skills-used)
11. [Repository structure](#repository-structure)
12. [Limitations & scope](#limitations--scope)

## Project overview

Client (Fictional): BeyondTech, a premium consumer electronics manufacturer considering whether to launch an installment financing program (Buy Now, Pay Later / 0% APR) for its flagship devices.

Engagement Question: *Should BeyondTech introduce an installment financing model, and if so, what structure, target segment, and rollout approach would maximize revenue while managing financial risk?*

BCG Role Simulated: Strategy Consultant, responsible for researching market trends, benchmarking competitors, designing and analyzing customer surveys, mapping stakeholder interests, and synthesizing a clear, data-backed executive recommendation.

Scope: Six structured tasks mirroring a real consulting engagement, from initial market research to final boardroom-ready recommendation.

## Executive summary & final recommendation

Recommendation: BeyondTech should launch a 0% APR, 18 to 24 month installment financing program focused on flagship devices ($800+), targeting consumers aged 25 to 44 with household incomes of $50,000+.

### Why this works

| Pillar | Evidence |
|---|---|
| Market Demand | 77% of 450 surveyed consumers have used similar financing plans; 74% say such programs increase their likelihood of purchasing premium tech |
| Competitor Validation | Company Y (mature 0% plans): +6 to 9% annual sales and profit growth; Company Z: initial profit dip during rollout, then +18.1% net income rebound and market share jump from 2% → 8% |
| Internal Alignment | Sales (Daniel), CFO (Elie), and CMO (Michael) see clear upside; CTO (Raj) and COO (Asha) concerns are operational and fully manageable with proper planning |
| Risk Mitigation | Credit risk addressed via strict scoring thresholds; brand risk addressed via transparent 0% messaging; cash flow impact addressed via dynamic provisioning and phased rollout |

### 12-Month phased implementation roadmap

```
Phase 1 (Months 0–3): Pilot
  ├── Select 2–3 flagship SKUs in North America and Europe
  ├── Integrate payment platform and establish credit scoring criteria
  ├── Train sales and customer service teams
  └── Soft launch to high-intent segments (loyalty members, trade-in customers)

Phase 2 (Months 3–6): Full Launch & Optimization
  ├── Expand across all flagship devices and key markets
  ├── Run A/B tests on financing terms (12mo vs. 18mo vs. 24mo)
  ├── Monitor KPIs: conversion rate, bad debt rate (<2% target), NPS
  └── Iterate messaging based on customer feedback

Phase 3 (Months 6–12): Scale & Personalize
  ├── Global expansion to additional markets
  ├── Integrate financing with loyalty and upgrade programs
  ├── Launch personalized offers based on customer profile and tenure
  └── Target 20%+ of total device sales via financing channel
```

## Task 1: Research & strategic messaging

### Objective
Apply the Pyramid Principle (conclusion-first structured communication) to synthesize market research and deliver a clear, evidence-backed strategic recommendation to BCG's project leadership via a professional email-style viability report.

### Inputs
- Pyramid Principle communication framework guide
- Consumer Mobile Trends Report (2025): *"Can You Hear Me Now?"*
- TechCo industry case study on evolving pricing models
- Sample professional email format for BCG internal communication

### Methodology
The analysis was structured using the MECE framework (Mutually Exclusive, Collectively Exhaustive) around three pillars:
1. Consumer Needs: What do customers want and why?
2. Financial Impact: What do the numbers say about financing programs?
3. Anticipated Challenges: What risks exist and are they manageable?

### Key findings

Consumer Needs & Preferences:
- 81% of consumers now prioritize the cost of their monthly payment over total device price when selecting a device or service plan, a shift toward payment flexibility over ownership cost.
- Consumers are 20% more likely to upgrade within their first year of ownership when installment plans are available, especially among tech-savvy and younger demographics who expect immediate access to the latest features.
- Sustainability-aligned and innovation-focused consumers see financing as a way to access premium products without financial compromise.

Financial Impact Evidence:
- TechCo, a recent market entrant using installment financing and unbundled pricing, grew its market share from 2% to 8% in two years, achieved 25 to 30% year-over-year customer base growth, and maintained 86% customer satisfaction (above industry averages), alongside 5 to 10% quarterly revenue increases directly attributable to financing adoption.
- Across tech device markets, installment financing drives 15 to 20% sales increases in key segments by converting aspirational buyers into active purchasers.

Anticipated Challenges:
- Regional credit infrastructure variability: in markets where banking systems are underdeveloped, default rates have reached 40%, which calls for localized credit assessment.
- Brand perception risk: initial concerns about "cheapening" premium products proved unfounded for TechCo: its transparent, consumer-first financing improved its brand reputation.

### Output
A structured Viability Report in email format, following the Pyramid Principle: recommendation stated upfront, supported by MECE arguments, each backed by specific data points. See `task1/Viability_Report.md`.

### Result
Recommended proceeding with installment financing. Consumer, financial and competitive evidence all favor adoption, and the challenges can be managed through targeted policy design.

## Task 2: Competitor financial benchmarking

### Objective
Analyze three years of financial data from competitor companies, representing different financing strategies, to quantify the impact of installment financing on sales, net income, and market position. Deliver findings as a slide-ready impact analysis.

### Inputs
- Three-year income statements and financial summaries for:
  - Company X: No financing program (control/baseline)
  - Company Y: Established 0% APR 12-month plan (5+ years active)
  - Company Z: Newly introduced 2% interest, up to 24-month plan (rollout during Year 0 to 1)
- Excel financial model (`task2/Company_Financials.xlsx`)

### Methodology
Year-over-year (YoY) delta analysis was performed across key financial metrics for each company, with visual bar-style ratings added for executive readers. The goal was to isolate the financial effect of financing programs from other business variables.

### Key findings

| Metric | Company X (No Financing) | Company Y (Mature 0%) | Company Z (New Launch) |
|---|---|---|---|
| Sales Growth Y0 → Y1 | +3.8% | +6.1% | +13.0% |
| Net Income Y0 → Y1 | +4.2% | +9.1% | -13.7% *(setup costs)* |
| Net Income Y1 → Y2 | +3.1% | +8.7% | +18.1% *(strong rebound)* |
| Interest Revenue Growth | 0% | 0% | +148% *(2% plans)* |

Visual Growth Comparison (Y0 → Y1 Sales):
```
X (no financing):  ████░░░░░░░░  +3.8%
Y (mature 0%):     ██████░░░░░░  +6.1%
Z (new launch):    ████████████  +13.0%
```

Net Income Trajectory:
```
Setup phase (Y0→Y1):     Z dips significantly due to integration & credit provisioning costs
Mature phase (Y1→Y2):    Z rebounds to +18.1%, far outpacing X (+3.1%) and matching Y (+8.7%)
```

### Key insights
- Short-term dip, longer-term gain: Companies launching financing for the first time experience a net income dip in Year 1 due to setup costs and credit provisioning, but recover strongly by Year 2.
- 0% plans drive volume without interest dependency: Company Y's sustained growth (+8.7% net income/year) suggests 0% financing generates revenue through higher sales velocity, with no reliance on interest margin.
- 2% interest adds a revenue diversification layer: Company Z's interest revenue grew +148%, providing an additional income stream, although volume uplift remains the main sales driver.

### Output
A PowerPoint impact analysis slide (`task2/Competitor_Impact_Analysis.pptx`) with YoY delta tables, visual ratings, and strategic narrative for executive presentation.

## Task 3: Customer survey design

### Objective
Design a low-bias customer survey to capture consumer attitudes, preferences and trade-off priorities around installment financing for premium tech devices. The survey must produce data that supports or refines the financing recommendation.

### Inputs
- Survey design best-practice guide (`task3/Survey_Tips.pdf`)
- Sample remote-work survey for structural reference (`task3/Sample_Survey.pdf`)

### Design principles applied
- Neutral framing: Questions avoid leading language to prevent response bias
- Demographic segmentation built in: Age, income, device ownership enable cross-tab analysis
- Trade-off elicitation: Forced-choice scenarios reveal priorities when respondents cannot have everything
- Concern capture: Open-ended and multi-select questions surface unexpected objections

### Survey structure (13 questions)

| Section | Questions | Purpose |
|---|---|---|
| Demographics | 1 to 3 | Age, household income, device ownership (enables segment analysis) |
| Financing Usage | 4 to 5 | Prior BNPL/installment experience (establishes baseline familiarity) |
| Purchase Preferences | 6 to 8 | Preferred payment models, term lengths, rate sensitivity |
| Trade-Off Scenarios | 9 to 10 | Forced-choice between competing financing structures |
| Concerns & Objections | 11 to 12 | Hidden fee fears, credit inquiry concerns, complexity hesitation |
| Purchase Intent | 13 | Likelihood of buying premium device with vs. without financing |

### Key design feature: Trade-off question
The centerpiece A/B/C scenario for a $1,200 laptop forced respondents to choose between:
- Option A: 0% APR over 24 months ($50/month, no down payment)
- Option B: 0% APR over 12 months ($100/month + $0 down payment)
- Option C: 3.9% APR over 18 months ($72/month, lower eligibility bar)

This question shows whether consumers prioritize the lowest monthly payment, the shortest total term or the broadest accessibility, which indicates the financing structure BeyondTech should lead with.

### Output
A 13-question Word document survey (`task3/Installment_Financing_Survey.docx`) ready for deployment via online survey platform, with answer types, instructions, and branching logic notes.

## Task 4: Survey data analysis

### Objective
Use a 450-response dataset to test the financing recommendation, identify the best product structure and surface consumer concerns that marketing and product design need to address.

### Inputs
- 450-response survey dataset (`task4/Survey_Data.pdf`) including:
  - Demographic breakdowns (age, income, geography)
  - Usage frequency and device ownership patterns
  - Financing term and rate preference matrices
  - Motivator rankings and concern frequency counts
  - Open-ended response word cloud

### Key findings

| Insight | Data Point | Strategic Implication |
|---|---|---|
| Prior financing usage | 77% of respondents have used a similar plan | High market familiarity: the education barrier is low |
| Purchase likelihood lift | 74% say financing increases their likelihood of buying premium tech | Direct conversion driver with strong ROI for BeyondTech |
| Top concern | Hidden fees: 101 responses (22% of sample) | Transparent 0% marketing is a must |
| Second concern | Credit inquiry impact: 87 responses | Consider soft-credit-check pre-qualification UX |
| Preferred term | 18 to 24 months at 0% strongly favored over 12-month options | Confirms longer-term, low-monthly-payment structure |
| Target segment | 25 to 44 age group, $50k+ HHI: highest intent and financing comfort | Primary audience for initial launch |

Survey Insight Visual (Relative Strength):
```
Prior BNPL Usage:          ████████████████████  77%
Purchase Likelihood Lift:  ████████████████████  74%
Top Concern (Hidden Fees): ████████████████████  101 responses
Preferred Term (18-24mo):  Strongly dominant across all income bands
```

### Segment analysis
- Age 25 to 34: Highest financing familiarity (82% prior use); primarily motivated by preserving monthly cash flow
- Age 35 to 44: Highest average ticket size and conversion intent; motivated by device capability and upgrade cycle alignment
- Age 45+: More cautious; hidden fee concern is highest in this group, so communication needs to be clear and simple
- Income <$50k: Higher interest in 24-month terms; default risk higher, stricter eligibility thresholds needed

### Output
Synthesized insight slides embedded in the results summary (`results/Task_Results_Summary.md`) and supporting the executive one-pager developed in Task 6.

## Task 5: Stakeholder mapping

### Objective
Identify, assess, and map the five key internal stakeholders at BeyondTech who will influence the adoption, design, or execution of the financing program. Knowing their motivations and concerns helps win buy-in and remove implementation barriers.

### Inputs
- Executive biographies and role context for five BeyondTech leaders (`task5/Stakeholder_Bios.pdf`)
- Stakeholder influence mapping framework

### Methodology
Each stakeholder was assessed on two dimensions:
1. Influence Level: How much authority do they have over the decision and implementation?
2. Alignment Level: How supportive are they based on their role's incentives and concerns?

### Stakeholder matrix

| Stakeholder | Role | Influence | Alignment | Primary Motivator | Primary Concern |
|---|---|---|---|---|---|
| Daniel | Head of Sales | High | High | Revenue growth & premium deal volume uplift | Sales team training time and longer sales cycles |
| Elie | CFO | High | High | New recurring revenue stream & Average Selling Price lift | Bad debt accumulation and accounts receivable ballooning |
| Michael | CMO | High | High | Brand differentiation and loyalty program integration | Customer confusion over fees / damage to premium image |
| Raj | CTO | Medium | Medium | Platform modernization and payment infrastructure upgrade | System integration complexity and PCI-DSS compliance burden |
| Asha | COO | Medium | Medium | Demand predictability and operational efficiency | Service volume spikes and supply chain / inventory scaling |

### Priority quadrant map

```
HIGH INFLUENCE + HIGH ALIGNMENT → Engage & Activate (Quick Wins)
  ✦ Daniel (Sales)  — Champion with revenue incentive
  ✦ Elie (CFO)      — Supporter with data-backed model
  ✦ Michael (CMO)   — Ally with brand upside narrative

MEDIUM INFLUENCE + MEDIUM ALIGNMENT → Manage & Address Concerns
  ◈ Raj (CTO)       — Engage early on integration timeline; stage tech rollout
  ◈ Asha (COO)      — Build operational buffer; provide demand forecasts
```

### Engagement strategy
- Daniel & Michael: Leverage as internal champions to rally cross-functional support; involve in pilot design to build ownership.
- Elie: Provide financial models showing bad debt scenarios with strict vs. loose credit thresholds; demonstrate provisioning controls.
- Raj: Stage technology integration to reduce complexity; prioritize PCI-compliant payment partners with proven APIs.
- Asha: Share competitive demand modeling; plan buffer inventory for pilot markets to absorb demand uplift.

### Output
Completed stakeholder influence map (`task5/Stakeholder_Map.pdf`) with priority ratings, motivators, concerns, and recommended engagement actions for each executive.

## Task 6: Executive one-pager & roadmap

### Objective
Combine the prior research, analysis and stakeholder insights into one executive one-pager. It must state the recommendation, rationale, financial expectations, risk mitigations and implementation roadmap concisely enough for a time-pressed C-suite audience.

### Inputs
- Task 1 to 5 outputs (viability report, competitor benchmarks, survey insights, stakeholder map)
- Executive presentation template and formatting guidelines

### Key design principles
- Conclusion first: the recommendation is in the opening line
- Data-backed: Every claim tied to a specific finding from competitor analysis or survey data
- Action-oriented: the roadmap gives concrete next steps
- Risk-transparent: each risk is named with its mitigation

### One-pager structure

| Section | Content |
|---|---|
| Recommendation | Launch 0% APR 18 to 24mo program on flagship devices for 25 to 44/$50k+ segment |
| Market Evidence | 77% prior usage, 74% purchase lift, TechCo 2%→8% market share example |
| Financial Case | Company Y: +8.7% sustained net income; Company Z: +18.1% rebound after setup year |
| Risk & Mitigation | Bad debt → strict credit scoring; Brand → transparent 0% messaging; Cash flow → phased launch |
| Stakeholder Alignment | Sales, CFO, CMO aligned; CTO/COO concerns addressed in roadmap |
| 12-Month Roadmap | 3-phase plan: Pilot → Full Launch → Scale (see Executive Summary section above) |

### Output
Single-page recommendation slide delivered as part of the PPTX/PDF deliverable suite. The one-pager stands alone: a reader with no prior context can follow the recommendation, the evidence and the path forward.

## Conclusion

This project covers a complete strategy consulting workflow, from an open-ended client question to an executive recommendation.

The data across all six tasks points to one answer: BeyondTech should launch a 0% APR installment financing program on its flagship devices, structured with 18 to 24 month terms, targeted at the 25 to 44 demographic with $50k+ household income, and rolled out in three phases over 12 months.

Why the recommendation holds up:
- It rests on consumer survey data (450 responses, 77% prior usage, 74% conversion lift)
- Competitor financial benchmarking supports it (Company Y's sustained +8 to 9% annual growth; Company Z's +18.1% net income rebound)
- It manages the main risks (bad debt, brand perception, cash flow timing) with specific mitigations
- It has internal stakeholder support from the three highest-influence executives, with plans to address the remaining operational concerns

## Skills used

`Advisory Services` · `Benchmarking` · `Competitive Analysis` · `Consumer Analytics` · `Data Synthesis` · `Financial Impact Forecasting` · `Pyramid Principle Communication` · `Stakeholder Mapping & Engagement` · `Survey Design` · `Trade-off Analysis` · `Executive Presentation` · `MECE Structuring` · `Risk & Mitigation Planning`

## Repository structure

```
theforage-bcg-strategy-consulting/
├── task1/
│   ├── Viability_Report.md          # Structured recommendation report (Pyramid Principle)
│   ├── Pyramid_Principle.pdf        # BCG communication framework reference
│   ├── Resources.pdf                # Consumer trends and TechCo case study
│   └── Sample_Email.pdf             # Professional email format reference
├── task2/
│   ├── Competitor_Impact_Analysis.pptx  # Financial benchmarking slide deck
│   ├── Company_Financials.xlsx          # Raw financial data (Companies X, Y, Z)
│   └── Company_Financials.pdf           # PDF export of financials
├── task3/
│   ├── Installment_Financing_Survey.docx  # 13-question customer survey
│   ├── Survey_Tips.pdf                    # Best-practice survey design guide
│   └── Sample_Survey.pdf                  # Reference survey for structural comparison
├── task4/
│   └── Survey_Data.pdf              # 450-response dataset with analysis visuals
├── task5/
│   ├── Stakeholder_Map.pdf          # Completed influence map with engagement notes
│   └── Stakeholder_Bios.pdf         # Executive biographies and role context
├── results/
│   └── Task_Results_Summary.md      # Cross-task results summary with diagrams
├── LICENSE
└── README.md                        # This file
```

## Limitations & scope

- All data is simulated or provided as part of The Forage BCG Strategy Consulting virtual experience.
- No real customer interviews, live A/B tests, or actual BeyondTech financials were used.
- Financial projections are directional only and should not be used for real investment decisions.
- Stakeholder profiles are fictional and do not represent real individuals.
- Scope is limited to the six defined tasks of the virtual experience.
- Analysis remains within the boundaries of the provided (simulated) data, no external data sources were used beyond the exercise materials.
