# Career Catalyst: Advisory, KPMG Virtual Experience Program

> A consulting simulation built on the KPMG CREATE framework, addressing wait times at a multi-site urgent care provider.

## Table of contents

1. [1. Project background](#1-project-background)
2. [2. The KPMG CREATE framework](#2-the-kpmg-create-framework)
3. [3. Task 1: Understanding the client's operations & analysing data](#3-task-1-understanding-the-clients-operations--analysing-data)
4. [4. Task 2: Leading practice research](#4-task-2-leading-practice-research)
5. [5. Task 3: Preparing the executive summary presentation](#5-task-3-preparing-the-executive-summary-presentation)
6. [6. Task 4: Initiative brainstorming](#6-task-4-initiative-brainstorming)
7. [7. Overall results & key findings](#7-overall-results--key-findings)
8. [8. Conclusion](#8-conclusion)
9. [9. Repository structure](#9-repository-structure)
10. [10. Skills used](#10-skills-used)

## 1. Project background

Client: Healthy Co, a regional urgent care network operating 25 facilities across the United States, serving approximately 10,000 patients per month and employing 3,000 staff members.

Business Problem:
Healthy Co's leadership engaged KPMG Advisory about one problem: *patients are waiting too long*. Preliminary complaints data and anecdotal feedback from facility managers pointed to inconsistent wait times, especially during morning rush hours, lunchtime, and early evenings. Long wait times were driving patient dissatisfaction, increasing operational costs (via overtime and repeat visits), and threatening the organisation's competitive position in a market where patients increasingly have walk-in alternatives.

Engagement Objective:
The engagement aims to:
- Quantify the scale and root causes of the wait-time problem.
- Identify evidence-based practices from comparable healthcare settings.
- Develop prioritized recommendations in an executive presentation.
- Generate a long list of initiatives to feed future innovation roadmaps.

Simulation Scope:
This folder covers four tasks that follow a KPMG advisory engagement, from data review to creative ideation, all built around the CREATE framework.

## 2. The KPMG CREATE framework

Every task used KPMG's CREATE framework, which breaks a consulting problem into six stages:

| Stage | Description |
|---|---|
| Clarify | Define the problem, client context, and constraints |
| Research | Gather relevant data, benchmarks, and leading practices |
| Explore | Examine data patterns, outliers, and root causes |
| Analyze | Draw evidence-based conclusions and size the opportunity |
| Test | Pressure-test recommendations against feasibility and impact |
| Execute | Package insights into a client-ready plan with a clear roadmap |

Each task maps to one or more of these stages.

## 3. Task 1: Understanding the client's operations & analysing data

### Background & objective

Before recommending anything, a consultant has to understand the client's operations. This task started with Healthy Co's Client Profile, which covers organizational structure, staffing model, patient demographics and current workflow, and then analyzed 4,984 raw patient visit records to find where, when and why waits were too long.

The analysis relied only on the data, not on assumptions or anecdote.

### Approach

Step 1: Data Cleaning & Preparation:
The raw Excel dataset contained timestamps for each stage of the patient journey: arrival, registration, vitals, doctor consultation, and discharge. The first step was to clean the data, handling blanks, correcting timestamp formatting, and removing records that were clearly erroneous (e.g., negative wait durations).

Step 2: Calculated Columns:
Six calculated columns were added from the raw timestamps:
- Registration Wait: time from arrival to registration desk
- Vitals Wait: time from registration to nurse assessment
- Doctor Wait: time from nurse assessment to doctor consultation
- Total Visit Time: end-to-end time from arrival to discharge
- Total Wait Time: sum of all non-clinical wait segments
- Wait Cost: estimated cost of wait time per visit, using Healthy Co's average revenue and capacity cost assumptions

Step 3: Pivot Table Analysis (9 Pivots):
A suite of nine pivot tables was built to slice the data across multiple dimensions:
- Wait time by hour of day (to identify peak congestion windows)
- Wait time by day of week (to detect weekly demand patterns)
- Wait time by individual doctor (to identify performance outliers)
- Wait time by diagnosis group (to understand patient complexity mix)
- Staff utilisation rates by shift and role
- Visit volume and average wait by facility (where data permitted)

Step 4: Data Visualisation:
Charts make the patterns easy to see: column charts for hourly trends, bar charts for doctor comparisons and a stacked chart showing the wait breakdown by stage.

### Results & key findings

| Finding | Detail |
|---|---|
| Peak congestion windows | Wait times exceeded 40 minutes during 9 to 10 AM, 12 to 1 PM, and 6 to 7 PM. The noon slot recorded the highest average at 48.3 minutes |
| Staffing variation | Nurse vitals processing time varied by 35% across staff, which suggests inconsistent protocols or training gaps |
| Doctor-level outlier | Dr. Balla averaged 29.6 minutes of doctor wait time per patient, compared to the facility average of ~18 minutes, translating to an estimated $1,482 per visit in excess wait cost |
| Patient volume by diagnosis group | Group 3 (low-acuity patients) represented 59% of total visit volume and had the shortest average visit time, making them ideal candidates for a Fast-Track triage lane |
| Overall average wait | Across all 4,984 visits, the mean total wait time was 39.7 minutes, well above the industry benchmark of 20 to 25 minutes for urgent care |

### Deliverable

`02_Understanding_Client_Operations/output/Healthy_Co_Data_Analysis_Task2.xlsx`
An Excel workbook with: cleaned data, six calculated columns, nine pivot tables, a visual dashboard tab, and a written summary of key insights.

## 4. Task 2: Leading practice research

### Background & objective

Data analysis identifies *what* is broken. Leading practice research answers *what works elsewhere*. This task required evaluating five pre-selected academic and industry resources relevant to urgent care operational efficiency, then selecting and recommending the two most applicable practices to Healthy Co, backed by evidence and tied explicitly to the findings from Task 1.

The goal was to act as an advisor and not just summarize the literature: filter for relevance, credibility and feasibility, then recommend with a rationale grounded in the client's data.

### Approach

Step 1: Resource Evaluation:
Each of the five provided resources was assessed across four dimensions:
- Relevance: How closely does the setting, problem, and scale match Healthy Co?
- Credibility: Is this peer-reviewed research, a credible industry report, or anecdotal?
- Recency: Is the evidence current enough to reflect today's urgent care environment?
- Actionability: Can the practice be realistically implemented at Healthy Co?

Step 2: Shortlisting & Recommendation:
Based on the evaluation matrix, two leading practices were selected as the strongest fit. The recommendation explicitly linked each practice back to Task 1 findings, for example, connecting the staffing variation data to the retraining practice.

### Results & selected leading practices

Leading Practice 1: Predictive Staff Scheduling:
*Source: National Urgent Care Centre Association case study*

Urgent care facilities that implemented demand-forecasting algorithms to dynamically adjust staffing levels saw:
- 15% reduction in average patient wait time
- 12% improvement in staff utilisation rates
- Reduced overtime costs through smarter pre-shift rostering

Why it fits Healthy Co: The pivot table analysis revealed that peak congestion is concentrated in predictable three-hour windows (9 to 10 AM, 12 to 1 PM, 6 to 7 PM). These windows are consistent enough to be modelled with a simple forecasting tool. Healthy Co does not need a sophisticated AI system. A rules-based scheduling model built on historical visit volume would be enough to start.

Leading Practice 2: Staff Retraining, Workflow Streamlining & Block Scheduling:
*Source: Peer-reviewed study on process improvement in ambulatory care*

A combined intervention targeting three levers simultaneously produced a 28% reduction in median wait time across studied facilities:
- *Staff retraining* standardised clinical protocols, reducing the variation in nurse vitals time.
- *Workflow streamlining* eliminated redundant documentation steps between the registration and vitals stages.
- *Block scheduling* staggered patient appointment slots to prevent simultaneous arrivals overwhelming triage.

Why it fits Healthy Co: The 35% variation in nurse vitals time is a directly addressable problem through standardised retraining. Block scheduling is also highly relevant given the sharp peak-hour congestion identified in the data.

### Deliverable

`03_Leading_Practice_Research/output/Healthy_Co_Task3_Completed.docx`
A completed research brief with evaluation summaries for all five resources, a recommendation of the top two practices, and a rationale section linking each recommendation to specific Task 1 data points.

## 5. Task 3: Preparing the executive summary presentation

### Background & objective

Analysis and research only matter if the client can understand, trust and act on them. This task combined Tasks 1 and 2 into a short PowerPoint presentation for Healthy Co's senior leadership team.

The deck had to run from problem to evidence to solution in six slides, in KPMG's presentation style.

### Approach

Step 1: Storyboarding:
Before touching PowerPoint, a narrative arc was mapped out. The storyboard logic followed a classic consulting structure:
- *Here is your situation* (what the data shows)
- *Here is what others have done* (leading practices)
- *Here is what we recommend you do* (actionable next steps)
- *Here is what success looks like* (projected impact)

Step 2: Slide Design:
Using the KPMG-provided presentation shell, each slide was built to balance data density with visual clarity. Design principles:
- One key message per slide (headline answers the "so what")
- Data visualisations from the Task 1 Excel workbook were incorporated directly
- A consistent colour palette and font hierarchy

Step 3: Self-Reflection Slide:
The final slide was a structured self-reflection on the consulting process, acknowledging what worked well, what could be improved, and what was learned.

### Deck structure

| Slide | Title | Content |
|---|---|---|
| 1 | Cover | Healthy Co Operational Efficiency Analysis, KPMG Advisory |
| 2 | Executive Summary | Three headline findings + projected financial impact ($180K to $250K in annual wait-cost savings) |
| 3 | Data Insights | Peak-hour wait chart, doctor outlier table, diagnosis group breakdown |
| 4 | Leading Practices | Two recommended strategies with fit-to-client rationale and evidence citations |
| 5 | Next Steps | 3-phase, 90-day implementation roadmap with owner assignments and milestones |
| 6 | Self-Reflection | Strengths, areas for improvement, and key personal learnings from the engagement |

### Results

The deck makes an evidence-based case for change. Its headline number, $180,000 to $250,000 in annual savings from reduced wait costs, improved throughput and avoided overtime, gives leadership a financial case for investing. The 90-day roadmap splits the work into phases to lower the perceived risk of change for a risk-averse healthcare client.

### Deliverable

`04_Preparing_Summary_Presentation/output/Healthy_Co_Wait_Time_Reduction_Strategy.pptx`
A six-slide executive presentation in KPMG style, with data visuals, leading practice summaries, financial impact estimates and an implementation roadmap.

## 6. Task 4: Initiative brainstorming

### Background & objective

Near-term recommendations tend to be incremental, so Healthy Co also needs a longer-term view. This task shifted from analysis to creative ideation: generating 10 to 15 patient-centered initiatives without limits on budget, technology readiness or organizational feasibility.

The secondary objective was to identify which additional KPMG service lines could support Healthy Co beyond the current engagement scope.

### Approach

Step 1: Unconstrained Ideation:
Initiatives were generated using a structured brainstorm template, with each idea rated on two axes:
- Patient Impact: How significantly would this improve the patient experience?
- Implementation Ease: How feasible is this to implement given Healthy Co's current capabilities?

The ideas span technology, process redesign, staffing and communication.

Step 2: Categorisation & Rationale:
Each initiative was assigned a category (Digital Innovation, Operational Redesign, Clinical Pathway, Patient Communication) and given a brief rationale explaining the connection to the core problem.

Step 3: KPMG Service Alignment:
For each cluster of initiatives, relevant KPMG service offerings were identified that could support implementation, which points to ways the engagement could expand.

### Results: 15 initiatives generated

| # | Initiative | Category | Rationale |
|---|---|---|---|
| 1 | Pre-Arrival Digital Check-In | Digital Innovation | Removes registration bottleneck; reduces lobby crowding |
| 2 | Real-Time Wait Transparency Dashboard | Patient Communication | Sets expectations; reduces perceived wait anxiety |
| 3 | Text-to-Seat Virtual Queue | Digital Innovation | Lets patients wait outside until called; frees physical space |
| 4 | AI Symptom Triage Chatbot | Clinical Pathway | Pre-sorts patients before arrival; flags high-acuity cases early |
| 5 | Low-Acuity Fast-Track Lane | Operational Redesign | Routes Group 3 patients (59% of volume) to dedicated express pathway |
| 6 | Predictive Peak-Hour Staffing Model | Operational Redesign | Dynamic scheduling based on historical demand patterns |
| 7 | Tele-Urgent Care Diversion | Clinical Pathway | Diverts appropriate cases to video consult; reduces in-person volume |
| 8 | On-Site Pharmacy Integration | Patient Experience | Eliminates post-visit pharmacy trip; improves discharge completion |
| 9 | Electronic Medical Records (EMR) Optimisation | Digital Innovation | Reduces documentation time between stages; speeds up handoffs |
| 10 | Community Health Navigator Programme | Patient Communication | Proactive outreach to repeat visitors to address root health causes |
| 11 | Standardised Nurse Vitals Protocol | Operational Redesign | Directly reduces the 35% variation identified in Task 1 data |
| 12 | Appointment Slot Block Scheduling | Operational Redesign | Staggers arrivals to prevent simultaneous triage demand spikes |
| 13 | Patient Satisfaction Pulse Survey (Post-Visit SMS) | Patient Communication | Captures real-time feedback to close the loop on experience improvements |
| 14 | Facility-Level Performance Scorecards | Operational Redesign | Creates accountability and friendly competition across 25 facilities |
| 15 | Voice-Activated Clinical Notation (AI Scribe) | Digital Innovation | Reduces doctor documentation burden; shortens per-patient consultation time |

### Additional KPMG services recommended

| Service Line | Relevance to Healthy Co |
|---|---|
| Digital Transformation & Technology | Required to implement Initiatives 1, 3, 4, 7, 9, 15, covering app development, EMR integration, and AI tooling |
| People & Change / Human Capital | Needed for staff retraining (Initiative 11), change management, and embedding new workflows sustainably |
| Customer Experience (CX) Transformation | Needed to redesign the end-to-end patient journey from a human-centred perspective, not just an operational one |

### Deliverable

`05_Initiative_Brainstorming/output/Healthy_Co_Initiative_Brainstorm_Completed.docx`
The completed brainstorm template with all 15 initiatives, impact and ease ratings, category tags and implementation rationales, plus the KPMG service alignment recommendations.

## 7. Overall results & key findings

Across the four tasks, the engagement sized Healthy Co's wait-time problem and set out a path to fix it.

### Quantified problem size

| Metric | Value |
|---|---|
| Average total wait time | 39.7 minutes (vs. 20 to 25 min industry benchmark) |
| Peak wait time | 48.3 minutes (noon slot) |
| Nurse vitals variation | 35% across staff |
| Doctor outlier excess cost | $1,482/visit (Dr. Balla) |
| Visits analysed | 4,984 patient records |

### Projected impact of recommendations

| Recommendation | Evidence-Based Impact |
|---|---|
| Predictive Staff Scheduling | 15% wait reduction, 12% utilisation improvement |
| Staff Retraining + Workflow + Block Scheduling | 28% median wait reduction |
| Combined implementation | Estimated $180,000 to $250,000 annual savings from reduced overtime, improved throughput, and lower per-visit wait costs |

### Innovation horizon

The 15 initiatives range from quick wins (Pre-Arrival Check-In, Fast-Track Lane) to longer-term digital projects (AI Triage Chatbot, Voice Scribe), so the work is useful beyond the immediate deliverables.

## 8. Conclusion

The simulation shows that operational improvement in healthcare can be achieved and measured with a structured, data-first approach.

Healthy Co's wait-time problem has identifiable causes. The data shows predictable peak windows, staffing variation that can be fixed and a large group of low-acuity patients who could be routed faster. None of these needs expensive technology or a multi-year transformation. The two leading practices selected, predictive scheduling and retraining with workflow streamlining, are implementable and financially justifiable.

The 90-day roadmap proposed in the executive presentation breaks this down into three phases:
1. Weeks 1 to 4: baseline measurement, staff retraining design and scheduling model scoping
2. Weeks 5 to 8: pilot implementation at 2 to 3 high-volume facilities, with process adjustments based on feedback
3. Weeks 9 to 13: full rollout across all 25 facilities, performance scorecard launch and initiative prioritization

Over the longer term, the Task 4 initiatives could move Healthy Co from reactive urgent care toward a more proactively managed, digitally enabled model, given the right partners and phased investment.

## 9. Repository structure

```
theforage-kpmg-advisory/
│
├── 02_Understanding_Client_Operations/
│   ├── input/
│   │   ├── KPMG Healthy Co Profile.pdf          # Client background and org structure
│   │   └── KPMG Healthy Co Raw Data.xlsx        # 4,984 raw patient visit records
│   └── output/
│       └── Healthy_Co_Data_Analysis_Task2.xlsx  # Cleaned data, 9 pivots, charts, summary
│
├── 03_Leading_Practice_Research/
│   ├── input/
│   │   ├── KPMG Task3 Resources.pdf             # 5 curated research resources
│   │   └── KPMG Task3 Template.docx             # Structured evaluation template
│   └── output/
│       └── Healthy_Co_Task3_Completed.docx      # Resource evaluations + top 2 recommendations
│
├── 04_Preparing_Summary_Presentation/
│   ├── input/
│   │   └── Presentation Shell.pptx              # KPMG-branded slide template
│   └── output/
│       └── Healthy_Co_Wait_Time_Reduction_Strategy.pptx  # 6-slide executive deck
│
├── 05_Initiative_Brainstorming/
│   ├── input/
│   │   └── Template - Initiative Brainstorm.docx  # Structured ideation template
│   └── output/
│       └── Healthy_Co_Initiative_Brainstorm_Completed.docx  # 15 initiatives + KPMG service recs
│
└── assets/
    ├── KPMG CREATE Prompts.pdf                  # Framework reference guide
    ├── KPMG PowerPoint Storyboard Training.pdf  # Presentation design training material
    ├── KPMG Presentation Tips for Effective Delivery.pdf
    └── Task 2_ Step-by-Step Guide.pdf           # Data analysis methodology guide
```

Each task folder follows the same `input/` → `output/` pattern, so each task can be traced from raw materials to deliverables.

## 10. Skills used

| Skill Area | Application in This Engagement |
|---|---|
| Data Literacy & Excel | Cleaned 4,984 records; built 9 pivot tables; engineered calculated columns; produced a data dashboard |
| Quantitative Analysis | Identified statistical outliers (Dr. Balla), calculated cost impact of wait time, and sized the improvement opportunity |
| Research & Synthesis | Evaluated 5 resources across credibility, relevance, recency, and actionability; distilled into two precise recommendations |
| Evidence-Based Advisory | Tied every recommendation to client data |
| Executive Communication | Designed a six-slide deck with a clear narrative arc, visual hierarchy, and a one-message-per-slide discipline |
| Creative Problem-Solving | Generated 15 patient-centric initiatives across four categories, rated by impact and ease |
| Strategic Thinking | Identified KPMG service expansion opportunities and framed a 90-day phased implementation roadmap |
| Structured Frameworks | Applied the KPMG CREATE Framework consistently across all four tasks |

This portfolio was prepared as part of the KPMG Virtual Experience Program (VEP), Career Catalyst: Advisory track. All client data and scenarios are simulated for educational purposes. Prepared: May 2026.
