# JPMorgan Investment Banking Virtual Experience Program (IB VEP)

Engagement: M&A advisory for WorldWide Brewing Co. on its acquisition of HappyHour Co.

## Table of contents

1. [Program overview](#program-overview)
2. [Task 1: Find M&A targets](#task-1-find-ma-targets)
3. [Task 2: Target information & auction process](#task-2-target-information--auction-process)
4. [Task 3: Financial analysis (DCF modeling)](#task-3-financial-analysis-dcf-modeling)
5. [Task 4: Investment recommendation](#task-4-investment-recommendation)
6. [Skills used](#skills-used)
7. [Final conclusion](#final-conclusion)

## Program overview

This folder holds the M&A advisory deliverables from the J.P. Morgan Investment Banking Virtual Experience Program on Forage. In the simulation I am an analyst on J.P. Morgan's M&A team, advising WorldWide Brewing Co. (client) on the potential acquisition of a Hong Kong-based beverage company.

The program has four tasks that follow the stages of a deal:

| # | Task | Core Activity |
|---|------|---------------|
| 1 | Find M&A Targets | Target screening & preliminary recommendation |
| 2 | Target Information & Auction Process | Company overview & structured auction summary |
| 3 | Financial Analysis | DCF modeling & valuation impact assessment |
| 4 | Investment Recommendation | Revised valuation & buy/hold/sell recommendation |

Together the four tasks produce the deal team's full set of deliverables, from first target screening to the final investment recommendation.

## Task 1: Find M&A targets

### Background

WorldWide Brewing Co. (led by CEO Carlos) is pursuing acquisitions in the Asia-Pacific beverage sector. The J.P. Morgan Hong Kong Director held a preliminary call with five potential acquisition targets to gauge interest and assess strategic fit. As the deal Analyst, the task was to review the call notes and full transcript, evaluate each target across a defined set of criteria, and draft a concise email recommendation to Carlos.

### Approach & methodology

The five targets were assessed across four dimensions:
1. Strategic fit: alignment with WorldWide Brewing's core beer and spirits portfolio
2. Ownership structure: feasibility of a clean, negotiable transaction
3. Financial health: revenue trajectory, profitability, and operational stability
4. Deal complexity: number of counterparties, regulatory considerations, and public vs. private status

Each target was classified as either Recommended or Not Recommended, with supporting rationale communicated in a structured email to Carlos.

### Results

| Target | Decision | Key Rationale |
|--------|----------|---------------|
| HappyHour Co. | Recommended | Strong brand, integrated operations, majority stake available via Happy Family holding |
| Spirit Bay | Recommended | Strong growth, manageable ownership structure |
| Bevy's Direct | Recommended | Vertically integrated, good margins, ownership transfer feasible |
| Hipsters' Ale | Not Recommended | 30 independent shareholders create prohibitive deal complexity and execution risk |
| Brew Co. | Not Recommended | Declining operations, public company process significantly increases timeline and cost |

### Deliverables

| File | Description |
|------|-------------|
| `task1/Task 1 - Notes From Call v2.pdf` | Call notes summarizing each target |
| `task1/Phone call transcript.pdf` | Verbatim transcript of HK Director's call |
| `task1/Task 1 - Email Template v2.docx` | Provided email template |
| `task1/Task1_Email_Recommendations.docx` | Final output: recommendation email to Carlos |

### Conclusion

Of the five targets reviewed, three were recommended for further diligence based on strategic alignment, clean ownership structures, and operational health. HappyHour Co. emerged as the primary target given the availability of a controlling stake through the Happy Family holding company, which makes it the best candidate for a near-term transaction on both strategic and structural grounds.

## Task 2: Target information & auction process

### Background

Following Carlos's approval to proceed with HappyHour Co. as the primary target, the deal team needed a short executive briefing. The task was to pull together company information, the ownership breakdown, historical and projected financials, preliminary valuation ranges and the auction process into a one-slide "2-pager" for the CEO.

### Approach & methodology

The 2-pager was structured across two components:

Company Overview Section:
- Ownership map: Happy Family holds ~60% controlling stake; remainder publicly traded
- Historical financials: Revenue, EBITDA, and margin trends (FY17 to FY20E)
- Preliminary valuation using comparable company EV/EBITDA multiples (10.0× to 11.5×)

Auction Process Section:
- Reviewed the formal Process Letter to extract key milestones and bid requirements
- Summarised the two-stage auction timeline with indicative and final bid deadlines
- Outlined documentation requirements (NDA, management presentations, data room access)

### Results

Key Financial Highlights (HappyHour Co.):

| Metric | Value |
|--------|-------|
| FY20E Revenue | ~$1,070mm |
| FY20E EBITDA | $300mm |
| EBITDA Margin | ~28% |
| Stake Available | 60% (Happy Family) |
| Indicative EV Range | ~$3,000mm to $3,500mm |
| Implied EV/EBITDA | 10.0× to 11.5× |

Auction Timeline Summary:

| Phase | Date Range | Activity |
|-------|-----------|----------|
| NDA & Management Presentation | Mar 19 to Apr 24 | Confidentiality agreements; initial company meetings |
| Indicative Bids | Apr 25 to May 13 | Non-binding offers submitted |
| Final Bids | Late May to Jul | Binding offers; exclusivity & close |

### Deliverables

| File | Description |
|------|-------------|
| `task2/Task 2 - Notes on HappyHour Co v3 (1).pdf` | Company background notes |
| `task2/Task 2 - Process Letter v3.pdf` | Formal auction process letter |
| `task2/Task 2 Template.pptx` | Provided PowerPoint template |
| `task2/HappyHour_2Pager_Carlos_FINAL_16x9.pptx` | Final output: 2-pager for Carlos (16:9) |

### Conclusion

The 2-pager gave Carlos a snapshot of HappyHour Co.'s investment case and the process requirements. At an indicative valuation of $3,000mm to $3,500mm (10 to 11.5× EBITDA), the deal fit WorldWide Brewing's acquisition appetite. The two-stage auction with a projected Q3 close left management time to plan integration in parallel.

## Task 3: Financial analysis (DCF modeling)

### Background

Following the submission of an indicative bid, news emerged that a fire at one of HappyHour Co.'s production facilities would hurt FY21 revenue and profitability. Anna (J.P. Morgan Director) tasked the Analyst with updating the Discounted Cash Flow (DCF) model to reflect revised FY21 forecasts and quantify the change in enterprise value, equity value, share price, and acquisition premium.

### Approach & methodology

Model Architecture (Perpetuity Growth DCF):
- Forecast period: FY21 to FY25 (5-year explicit forecast)
- Terminal value method: Gordon Growth Model (perpetuity growth)
- Discount rate: WACC (provided as model input)
- Terminal growth rate (g): 1.0% (long-run nominal)
- Valuation date: FY21 start (discounted to present)

FY21 Revision Process:
1. Replaced preliminary FY21 revenue ($1,256mm) with fire-adjusted estimate ($1,100mm)
2. Reduced gross margin assumption to reflect lost production leverage
3. Maintained FY22 to FY25 growth rates intact (fire treated as one-time, not structural)
4. Recalculated Free Cash Flow (FCF), Net Present Value (NPV), terminal value, and equity bridge

### Results

FY21 Revised vs. Preliminary Forecast:

| Line Item | Preliminary | Post-Fire | Change |
|-----------|-------------|-----------|--------|
| Revenue | $1,256mm | $1,100mm | −$156mm (−12.4%) |
| Gross Margin % | ~50.5% | 50.0% | −50bps |
| Gross Profit | ~$634mm | $550mm | −$84mm |
| EBITDA | ~$75mm | −$9.8mm | −$84.8mm |

Valuation Bridge: Preliminary → Revised:

| Metric | Preliminary | Revised (Post-Fire) | Change |
|--------|-------------|---------------------|--------|
| Enterprise Value | $803mm | $738.5mm | −$64.5mm (−8%) |
| Net Debt (assumed) | $85mm | $85mm | n/a |
| Equity Value | $718mm | $653.9mm | −$64.1mm |
| Share Price | 361c | 328.6c | −32.4c |
| Premium to Market | 118.8% | 99.1% | −19.7pp |

> Note: Terminal value is about 49% of total NPV, so much of HappyHour's value rests on FY22 onward recovery and long-run growth, which the fire largely leaves alone.

### Deliverables

| File | Description |
|------|-------------|
| `task3/Happy Hour Co - Forecasts_v2.xlsx` | Company 5-year forecast plan |
| `task3/NBA BASIC - Happy Hour Co - DCF model v2 (3).xlsx` | Basic DCF template |
| `task3/NBA ADVANCED - Happy Hour Co - DCF model v2 (1).xlsx` | Advanced DCF template |
| `task3/NBA Happy Hour Co - DCF model v2 (5) (3).xlsx` | Working model (iterative) |
| `task3/HappyHour_DCF_Task4_Final.xlsx` | Final output: post-fire DCF model |

### Conclusion

The fire disrupted HappyHour Co.'s FY21 earnings and pushed EBITDA negative for the year. Because the incident is not structural and medium- to long-term growth is intact, the valuation impact is limited to about 8% (−$64.5mm on EV). The revised enterprise value of $738.5mm stays above the bid floor set by DownUnder Beverages ($650mm+), so the investment thesis holds.

## Task 4: Investment recommendation

### Background

With the revised DCF model in hand and new intelligence that DownUnder Beverages (a competing bidder) has submitted a binding offer above $650mm, the deal team had to decide how WorldWide Brewing should respond. Anna asked me to write a recommendation email to the WorldWide Brewing leadership team that combines the fire impact, the competitive landscape and the revised valuation into clear guidance.

### Approach & methodology

The recommendation rests on three analyses:

1. Materiality of the fire impact:

| Horizon | Assessment | Rationale |
|---------|-----------|-----------|
| Short-term (FY21) | Significant | EBITDA swings from +$75mm to −$9.8mm; cash burn year |
| Medium-term (FY22 to FY25) | Moderate | Recovery path to $112mm+ EBITDA; growth rates preserved |
| Long-term (Terminal) | Limited | Terminal value (49% of NPV) anchored in structural growth; only 8% total EV impact |

2. Offsetting factors:
- The fire is a one-time operational disruption, not a structural impairment of the brand, distribution network, or customer relationships
- FY21 NWC release partially offsets the negative EBITDA impact on free cash flow
- Long-run terminal growth rate of 1% remains supportable given category dynamics
- Recovery to positive EBITDA from FY22 onwards ($112mm+) is credible and already forecasted

3. Competitive landscape and bid credibility:
- DownUnder Beverages submitted a binding offer exceeding $650mm, establishing a credible valuation floor
- Two private equity firms and one US-based brewer also participated in the process, which shows the auction was genuine
- The binding offer deadline (Friday) and projected Q3 close suggest informed bidders, and the market does not appear to treat the fire as a deal-breaker

### Results

Final Valuation Summary:

| Metric | Preliminary | Revised | Change |
|--------|-------------|---------|--------|
| Enterprise Value | $803mm | $738.5mm | −$64.5mm (−8%) |
| Share Price | 361c | 328.6c | −32.4c |
| Acquisition Premium | 118.8% | 99.1% | −19.7pp |
| vs. DownUnder Floor ($650mm) | +23.5% | +13.6% | n/a |

Recommendation: Proceed with a binding offer at $738.5mm EV (328.6c/share, ~99% premium). This price:
- Remains well above the credible competitive floor of $650mm+ (DownUnder)
- Reflects the actual economic impact of the fire without overpaying pre-incident
- Positions WorldWide Brewing competitively against PE and strategic bidders
- Leaves room to negotiate if DownUnder escalates, given the 13.6% spread to floor

### Deliverables

| File | Description |
|------|-------------|
| `task4/Task 4 - Article v3.pdf` | News article on DownUnder's competitive bid |
| `task4/NBA Happy Hour Co - DCF model - Task 4 - Revised Template.xlsx` | Revised DCF template for final recommendation |
| `task4/Task 4 - Template - Revised.pptx` | Email template |
| `task4/Task4_Email_Recommendation_Final.pptx` | Final output: investment recommendation email |

### Conclusion

Despite the short-term earnings hit from the fire, HappyHour Co. is still a sound acquisition target with a clear path to recovery. The revised valuation of $738.5mm adjusts the preliminary offer through the model, and the active competitive process suggests the wider market agrees. Proceeding at the revised price balances risk against the need to stay competitive.

## Skills used

| Skill | How It Was Applied |
|-------|--------------------|
| M&A Target Screening | Evaluated 5 targets across strategic fit, ownership structure, financial health, and deal feasibility |
| Financial Modeling | Built and updated a full DCF model linking income statement, FCF, terminal value, and equity bridge |
| DCF Valuation | Applied the perpetuity growth (Gordon Growth) method; modelled WACC and terminal growth sensitivity |
| Scenario Analysis | Quantified the valuation impact of a discrete operational shock (fire) on a multi-year forecast |
| Client Communication | Drafted CEO-level emails and a 2-pager presentation with clear narrative and concise takeaways |
| Competitive Intelligence | Assessed bid credibility, competitive dynamics, and floor pricing from rival bidder intelligence |
| Materiality Assessment | Structured short-, medium- and long-term impact framework for the decision |
| Presentation Design | Created the slide deliverables (16:9 2-pager and recommendation email) |
| Strategic Reasoning | Combined financial data, market intelligence and deal dynamics into a single recommendation |
| Change Management | Managed client expectations through a material valuation revision while maintaining deal confidence |

## Final conclusion

The program covered a full M&A advisory workflow for WorldWide Brewing Co.'s potential acquisition of HappyHour Co., from target screening to a final investment recommendation.

### Investment case summary

HappyHour Co. is an established Hong Kong beverage company with a strong brand, about 28% EBITDA margins and a controlling stake available through the Happy Family holding entity. A warehouse fire disrupted FY21 earnings, but the DCF shows the long-term value drivers are intact, and the total valuation impact is about 8%.

### Key findings

| Finding | Detail |
|---------|--------|
| Revised Enterprise Value | $738.5mm (down from $803mm preliminary) |
| Fire Impact | −8% on EV; contained to FY21; structural growth unaffected |
| Acquisition Premium | 99.1% to last traded price (revised from 118.8%) |
| Competitive Floor | $650mm+ (DownUnder Beverages binding offer) |
| Headroom Above Floor | +13.6% at revised bid price |
| Terminal Value Weight | ~49% of NPV, largely insulated from FY21 shock |

### Final recommendation

> Proceed with due diligence and submit a competitive binding offer at $738.5mm EV (328.6c/share, ~99% premium to market).

The recommendation rests on three conclusions:
1. The fire is a transient event, not a structural impairment of the business
2. The revised valuation remains 13.6% above the credible competitive floor, which gives adequate protection
3. The active participation of DownUnder, two PE firms, and a US brewer supports the price, and the risk of losing the asset to a competitor outweighs the modest valuation uncertainty

J.P. Morgan Investment Banking Virtual Experience Program (IB VEP) | Forage
Simulated role: J.P. Morgan M&A analyst advising WorldWide Brewing Co.
Completed: May 2026
