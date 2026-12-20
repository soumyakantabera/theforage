# Commercial Card Analytics Case Study: Client Needs Assessment to Executive Reporting

Citi Treasury and Trade Solutions (TTS), Forage Virtual Experience Program

## Table of contents

- [Project overview](#project-overview)
- [Program context](#program-context)
- [Tasks, approach, and results](#tasks-approach-and-results)
  - [Task 1: Client discovery and needs assessment](#task-1-client-discovery-and-needs-assessment)
  - [Task 2: Commercial card product concept and pitch deck](#task-2-commercial-card-product-concept-and-pitch-deck)
  - [Task 3: Fee modelling and transaction analysis](#task-3-fee-modelling-and-transaction-analysis)
  - [Task 4: Leadership insights presentation](#task-4-leadership-insights-presentation)
- [Skills used](#skills-used)
- [Limitations and scope](#limitations-and-scope)
- [Repository structure](#repository-structure)
- [Conclusion](#conclusion)

## Project overview

This folder documents the commercial card case study I completed in the Citi Forage Virtual Experience Program (Treasury and Trade Solutions track). The program simulates the day-to-day work of a junior product or business analyst on Citi's commercial card team. It has four exercises that build on one another, from client discovery to an executive presentation.

The scenario centres on a long-standing Citi client named Joe, who owns a growing multi-location food-franchise chain. Joe's business is expanding rapidly, his expense management is becoming unmanageable, and Citi sees an opportunity to deepen the relationship by introducing a tailored commercial card product. The four tasks trace that opportunity from the first client conversation through product design, financial modelling, and leadership sign-off.

All client details, transaction data, and business figures are synthetic and provided by the Forage program for educational purposes. No real Citi client data or live systems are involved.

## Program context

| Item | Detail |
|---|---|
| Program | Citi Forage Virtual Experience, Treasury and Trade Solutions |
| Track | Commercial Card Analytics |
| Completed | May 2026 |
| Format | Self-paced; four sequential case exercises |
| Dataset | 5,000-row synthetic corporate card transaction file |

## Tasks, approach, and results

### Task 1: Client discovery and needs assessment

#### Background
Before recommending any product, a good analyst needs to understand the client's world. Joe's franchise chain has grown to multiple locations, each with its own expenses, employees making purchases on various cards, and limited central visibility. Citi needs structured information to design the right solution.

#### Approach
Using the email template and question-design guidance provided by the program, I drafted a client-discovery questionnaire addressed to Joe, in three sections:

1. Current expense management: How does Joe track spending today? What tools, cards, or processes are already in place? How many employees make purchases on behalf of the business?
2. Pain points and friction: Where does the current process break down? Are there recurring issues with receipts, reconciliation, reimbursements, or spend limits?
3. Business direction: How many locations does Joe plan to open in the next 12 to 24 months? Does he anticipate international expansion? What does "better expense management" look like to him?

The questions were written to balance open-ended responses (which surface unexpected pain points) with structured options (which make it easy for a busy client to respond quickly). The tone is warm and respects Joe's time.

#### Result
A questionnaire email in DOCX and PDF. A Citi relationship manager can send it as is to collect what is needed to move from discovery to recommendation: spend volume, employee headcount, current banking relationships and growth trajectory.

Output files: `Task_1_Client_Discovery/output/Questionnaire_Email_to_Joe.docx` · `.pdf`

### Task 2: Commercial card product concept and pitch deck

#### Background
With the client profile from Task 1, the next step is to turn those needs into a product pitch. The aim is a commercial card that solves Joe's problems and shows Citi's advantages.

#### Approach
I designed a four-slide pitch deck (built on the programme template) introducing the FranchiseFlex Commercial Card, a product concept tailored specifically to franchise businesses with distributed employee spend. The deck was structured as follows:

1. Slide 1: The Client Challenge: A concise summary of Joe's pain points: fragmented spend across locations, lack of real-time visibility, manual reconciliation burden, and plans to expand internationally.
2. Slide 2: Product Overview and Key Features: The FranchiseFlex card offers per-location spend controls, a centralised online dashboard with real-time transaction feeds, automated monthly reporting, built-in foreign transaction capability for international growth, and an integration API for popular accounting software.
3. Slide 3: Pricing and Incentives: A transparent fee structure (annual card fee, foreign transaction rate, and a tiered cashback scheme on high-volume spend categories) plus a limited-time launch offer waiving the first-year fee for clients who onboard within the quarter.
4. Slide 4: Why Citi: A brief competitive positioning slide highlighting Citi's global network, TTS platform stability, and dedicated relationship-manager support.

Each slide has little text and one message, so a decision-maker can take in the proposition in under two minutes.

#### Result
A four-slide pitch deck that a Citi product or relationship manager could present to a franchise client with few changes. It ties Joe's stated challenges to specific product features in plain language.

Output file: `Task_2_Card_Pitch/output/Citi_FranchiseFlex_Commercial_Card_Pitch.pptx`

### Task 3: Fee modelling and transaction analysis

#### Background
The most analytically intensive task: the program provided a raw Excel file containing 5,000 synthetic corporate card transactions spanning multiple clients, regions, payment types, and months. The goal was to build a financial model that calculates fee revenue, surfaces patterns and allows scenario testing.

#### Approach
I constructed the fee analysis workbook from scratch in Excel, organising it into clearly labelled worksheets:

Fee Calculation Engine:
- Applied dynamic fee formulas referencing a centralised parameter table (interchange rate, foreign transaction surcharge, annual card fee per client tier) so that changing any single rate instantly recalculates revenue across all 5,000 rows.
- Separated domestic and international transactions to apply the correct surcharge logic.

Summary Tables (Pivot-style):
- *By Client:* Total spend, total fees generated, average transaction size, and fee yield percentage, immediately showing which clients drive the most fee income.
- *By Region:* Spend and fee breakdown across geographies, revealing whether certain regions are over- or under-represented.
- *By Payment Type:* Split between credit, charge, and virtual card transactions, highlighting the mix and its fee implications.
- *By Month:* A 12-month trend view to identify seasonality or growth patterns in spend and fee income.

Competitive Fee Comparison:
- Mapped Citi's fee structure against two competitor commercial card products (constructed from publicly available reference data provided in the programme), comparing annual fees, foreign transaction rates, and cashback terms side-by-side.

Charts (three embedded visualisations):
- *Spend Distribution by Client:* Bar chart showing relative client contribution to total portfolio spend.
- *Payment Mode Mix:* Pie chart of transaction volume by payment type.
- *Monthly Fee Revenue Trend:* Line chart showing fee income over the 12-month window.

#### Result
A formula-driven Excel workbook that works as both a revenue model and an analytical summary. Key findings from the dataset:

- A small number of clients account for a disproportionately large share of total spend, indicating client concentration risk that deserves attention in the leadership presentation.
- Virtual card transactions, while fewer in number, carry a higher average transaction value and therefore a higher fee yield per transaction.
- Spend peaks in certain months, suggesting seasonal patterns that could inform targeted promotions or limit adjustments.
- Citi's fee structure is competitive on annual fees but has room to improve on foreign transaction rates relative to at least one competitor.

The model is designed so a colleague can update the fee parameters and immediately see the impact without needing to understand every formula.

Output file: `Task_3_Fee_Analysis/output/Citi_Commercial_Card_Fee_Analysis.xlsx`

### Task 4: Leadership insights presentation

#### Background
The final task combines the client insight, product concept and data findings into a five-slide executive presentation that senior leadership can review quickly and act on.

#### Approach
I built the leadership deck on the programme slide template. Each slide has one central message supported by a chart or table pulled directly from the Task 3 workbook:

1. Portfolio Snapshot: High-level metrics, total spend, total fee income, number of active clients, and portfolio growth rate, giving leadership an immediate sense of scale.
2. Client Concentration Analysis: A ranked view of spend by client with a visual callout of the top-three clients' combined share. This slide explicitly names the concentration risk and frames it as both a vulnerability and a cross-sell opportunity.
3. Payment Mix and Fee Yield: The payment type breakdown with an overlay of fee yield per type, making it clear that shifting clients toward virtual or charge products would improve fee income without increasing spend volume.
4. Competitive Positioning: A simplified side-by-side fee comparison showing where Citi leads and where there is a gap, informing potential product or pricing adjustments.
5. Recommendations: Three of them:
   - Diversify the client base: prioritise onboarding mid-tier franchise clients to reduce reliance on the top-three accounts.
   - Promote virtual card adoption: run a targeted campaign for existing clients to migrate routine purchases to virtual cards, improving fee yield.
   - Review the foreign transaction fee: consider a rate reduction for high-spend clients to close the competitive gap and support clients with international operations (directly relevant to Joe).

Formatting decisions: charts were sized and positioned so they read clearly at a glance, slide titles were written as conclusions rather than topic labels (e.g. "Top 3 clients represent 58% of portfolio spend" rather than "Client Breakdown"), and no slide exceeds five bullet points.

#### Result
A five-slide presentation that senior leadership can act on in one meeting. It covers the portfolio, the risks, the opportunities and three immediate steps, and it draws directly on the Task 3 data and the Task 2 product thinking.

Output file: `Task_4_Leadership_Insights/output/Yoyo_Card_Leadership_Insights_Final.pptx`

## Skills used

| Skill Area | How It Was Applied |
|---|---|
| Client discovery | Structured questionnaire design; translating business context into targeted questions |
| Product thinking | Mapping pain points to product features; building a business case narrative |
| Financial modelling | Dynamic, parameter-driven fee calculations; scenario sensitivity |
| Data analysis | Aggregation and summarisation of 5,000 transactions; identifying concentration and mix patterns |
| Data visualisation | Chart selection and design for different audiences (client vs. leadership) |
| Executive communication | Slide decks written for decision-makers; conclusion-first titles; no unnecessary detail |
| Assumption documentation | Clearly scoping what is known, estimated, and out of scope at every stage |

## Limitations and scope

This is a structured learning simulation with clear boundaries:

- All data is synthetic. The 5,000-row transaction file and all client details were provided by the Forage programme. They do not represent real Citi clients, actual transaction volumes, or live revenue figures.
- The FranchiseFlex card is illustrative. The product concept, its features, pricing, and promotional offer were designed to satisfy the case requirements. They are not a real Citi product.
- No advanced modelling. The analysis relies on aggregation, pivot-style summaries, and charting, which is appropriate for the scope of the exercise. Forecasting, regression, or ML-based approaches were not within scope.
- Single data source. In a real engagement, the recommendations would be validated against additional data (client interviews, market benchmarks, internal pricing databases). Here they are grounded in the provided dataset and case prompts only.
- No live systems. Nothing in this repository connects to any Citi platform, API, or internal system.

## Repository structure

```
theforage-citi-services/
├── README.md
├── Task_1_Client_Discovery/
│   ├── input/
│   │   ├── Task 1 - Tips on asking questions_.pdf    ← programme guidance
│   │   └── Task_1-Email Template.docx                ← starting template
│   └── output/
│       ├── Questionnaire_Email_to_Joe.docx           ← final deliverable
│       └── Questionnaire_Email_to_Joe.pdf
├── Task_2_Card_Pitch/
│   ├── input/
│   │   ├── Citi - TTS - Task 2 - Template.pptx      ← slide template
│   │   └── Task_2-Customer Finding_.pdf              ← client profile brief
│   └── output/
│       └── Citi_FranchiseFlex_Commercial_Card_Pitch.pptx
├── Task_3_Fee_Analysis/
│   ├── input/
│   │   ├── Task_3-Raw Data.xlsx                      ← 5,000-row transaction file
│   │   └── Task_3-Model Solution_.xlsx               ← reference model
│   └── output/
│       └── Citi_Commercial_Card_Fee_Analysis.xlsx    ← fee model + charts
└── Task_4_Leadership_Insights/
    ├── input/
    │   └── Citi TTS - Task 4 - Slides Template.pptx
    └── output/
        └── Yoyo_Card_Leadership_Insights_Final.pptx
```

## Conclusion

This case study follows an analyst workflow from the first client conversation to a leadership presentation. Each task feeds the next: the discovery questionnaire shapes the product concept, the product concept sets what the fee model needs to prove, and the fee model's findings drive the leadership recommendations.

The main takeaway is that portfolio health depends on more than total spend. The data showed client concentration, an underused payment type with a better fee profile and a pricing gap on foreign transactions. All three are easy to miss when looking only at top-line revenue. Presenting them to senior leadership in an actionable form, without burying them in spreadsheet detail, was the core skill the programme tested.

The exercise also reinforced three habits: document assumptions explicitly, keep models transparent enough for someone else to audit, and connect every finding back to a business decision. A well-built Excel model that no one can interpret is no better than a rough estimate on a whiteboard.

The project shows that I can take an analytical engagement from understanding the client to designing a solution, modelling the financials and communicating the results. I am happy to walk through any part of the work in an interview.

Completed May 2026 · Citi Forage Virtual Experience Program, Treasury and Trade Solutions, Commercial Card Track
