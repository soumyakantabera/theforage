# Citi Investment Banking Job Simulation: Best Buy M&A Case

Best Buy is a strong M&A target: a consumer technology retailer that has gone digital, trades at a large discount to its peers and has a path to re-rating through membership economics and operating leverage.

Target Company: Best Buy Co., Inc. (NYSE: BBY)

## Table of contents

- [Repository purpose](#repository-purpose)
- [Task-by-task breakdown](#task-by-task-breakdown)
  - [01_Target_Profile/: M&A target company profile](#01_target_profile-ma-target-company-profile)
  - [02_IS_Model/: Financial modeling basics](#02_is_model-financial-modeling-basics)
  - [03_Trading_Comps/: Spreading comps](#03_trading_comps-spreading-comps)
  - [04_Key_Findings/: Synthesize key findings](#04_key_findings-synthesize-key-findings)
  - [executive_summary/](#executive_summary)
- [What the submission covers](#what-the-submission-covers)

## Repository purpose

This folder holds my submission for a Citi-style investment banking M&A simulation. It follows the workflow an analyst uses to evaluate an acquisition target: company profile, financial model, comparable company analysis and a written synthesis. All source materials and final deliverables are included.

## Task-by-task breakdown

### 01_Target_Profile/: M&A target company profile

Context: On live deals the first deliverable is usually a one-page company profile that the deal team and clients can scan quickly. It has to be accurate and show the main investment highlights and risks.

Objective: Populate the provided skeleton template with accurate financial data, enterprise value build-up, leadership information, and recent strategic developments.

Input Files:
- `Target Profile Skeleton.pptx`: Pre-formatted template with placeholders for founded year, store count, revenue, EBITDA, EV bridge, leadership, and recent news.
- `Best Buy Q3FY23 Results.pdf`: Primary source document containing Q3 financials, balance sheet (for debt and cash figures), leadership mentions, and discussion of the Totaltech membership launch.

Output:
- `Best_Buy_Company_Profile.pptx`: One-slide profile with:
  - Company snapshot (founded 1966, 1,144 stores, ~$51.3B revenue, ~$3.3B EBITDA)
  - Enterprise Value build-up (~$18.47B) using the standard formula (Market Cap + Short-term Debt + Long-term Debt minus Cash)
  - Full leadership team (Corie Barry, CEO, Matt Bilunas, CFO, Jason Bonfig, Chief Customer Officer, etc.)
  - Strategic news summary on the launch of Totaltech, its margin implications, and long-term value creation potential

### 02_IS_Model/: Financial modeling basics

Context: Every M&A process requires a defensible financial model. Analysts build driver-based projections that the deal team can sensitize for different scenarios (base, upside, downside) and use as the foundation for valuation work (DCF, LBO, accretion/dilution).

Objective: Construct a clean, formula-driven 5-year income statement projection model using 2022 actuals and the prescribed operating assumptions.

Input Files:
- `IS Template.xlsx`: Blank income statement template with proper line-item structure and formatting conventions.
- `FY22 Annual Report.pdf`: 10-K filing providing the actual 2022 figures for Revenue ($51.8B), COGS, SG&A, and other line items.

Output:
- `Best_Buy_IS_Projection_Model.xlsx`: Fully linked 5-year model (2022A to 2027P) with:
  - 10% YoY revenue growth throughout the projection period
  - COGS margin declining linearly from 77% to 76%
  - SG&A margin declining linearly from 16.5% to 16%
  - Depreciation stepped up to 1.5% of revenue after 2022
  - Amortization held constant at $100M
  - Interest expense and tax rate held constant at 20%
  - All calculations flow left-to-right with proper cell references (no hardcoded values in projected years)

Key Outputs: Revenue grows to $83.3B by 2027; EBITDA margin expands to 7.0%; Net Income reaches $4.24B.

### 03_Trading_Comps/: Spreading comps

Context: Trading comps are the fastest way to benchmark valuation. A well-built comps table with live formulas allows the team to instantly see how the target trades relative to peers and identify re-rating potential or over/undervaluation.

Objective: Populate the trading comps template for Best Buy plus seven peer big-box retailers, apply consistent formatting and sign conventions, and calculate mean/median multiples.

Input Files:
- `Trading Comps Template (1).xlsx`: Pre-formatted blank comps sheet with columns for Price, Market Cap, Enterprise Value, Revenue, EBITDA, margins, and multiples.

Output:
- `Best_Buy_Trading_Comps_Analysis.xlsx`: Comps table with:
  - All multiples calculated with live Excel formulas (EV/Revenue = EV ÷ Revenue, EV/EBITDA = EV ÷ EBITDA, etc.)
  - Mean EV/Revenue: 1.18x | Median: 1.12x
  - Mean EV/EBITDA: 13.9x | Median: 11.5x
  - Best Buy trading at only 5.75x EV/EBITDA, a discount of about 50% to the peer median, which points to re-rating upside as Totaltech scales and margins expand

### 04_Key_Findings/: Synthesize key findings

Context: After completing the quantitative work, the analyst must synthesize the qualitative story, what is the company's strategy, where is it going, and what are the key value drivers and risks? This becomes the foundation of the investment memo and client discussions.

Objective: Read the full 2022 Investor Update and distill the company's strategic path forward into a concise, stakeholder-focused summary.

Input Files:
- `2022 Investor Update.pdf`: 92-page investor presentation (March 2022) covering FY22 results, FY23 outlook, Totaltech strategy, omnichannel evolution, and long-term financial targets.

Output:
- `Key_Findings_Summary.md`: Summary covering:
  - Record FY22 performance that already exceeded the original FY25 targets set in 2019
  - Raised FY25 goals ($53.5 to 56.5B revenue, 6.3 to 6.8% non-GAAP operating margin)
  - Three strategic pillars: (1) unique tech solutions provider for the connected home, (2) customer-centric ecosystem via Totaltech + omnichannel, (3) operational excellence and efficiency investments
  - Totaltech as the central growth driver (recurring revenue + higher lifetime value) despite near-term margin pressure

### executive_summary/

Contains the M&A investment thesis, including:
- Valuation context (Best Buy at ~5.8x EV/EBITDA vs. peers at 11.5x median)
- Value drivers table (Totaltech, omnichannel, Best Buy Ads, store optimization, category expansion)
- Key risks and mitigants
- Recommended next steps for the deal team (LBO modeling, synergy identification, Totaltech unit economics deep-dive)

## What the submission covers

- Workflow: profile, model, comps and a written synthesis, the same sequence a junior banker follows on a live deal
- Models: formula-driven, with no hardcoded values in projected periods
- Formatting: consistent, with standard sign conventions and a traceable path from input to output
- Thesis: why Best Buy looks undervalued and what could close the gap
- Sources: every source document and deliverable is included

Total size: about 23 MB, mostly the source PDFs.

