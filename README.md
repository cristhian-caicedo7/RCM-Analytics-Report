# Revenue Cycle Analytics Report 

An end-to-end Revenue Cycle Management (RCM) analytics project built in **Power BI, DAX, Excel and Python**. It analyzes 6,000 synthetic healthcare claims to answer a practical question: **where do we lose revenue, and what should we fix first?**

> **Data disclaimer:** All data in this repository is **fully synthetic**. No real patients, claims, payers' contracts or employer data are used. Payer names are labels only. Some patterns were built into the simulation on purpose (see [Data](#data)).

---

## Dashboard preview

| Executive Summary | Denials |
|---|---|
| ![Executive Summary](docs/Screenshots/01_executive_summary.png) | ![Denials](docs/Screenshots/02_denials.png) |

| A/R Aging | Recommendations |
|---|---|
| ![A/R Aging](docs/Screenshots/03_ar_aging.png) | ![Recommendations](docs/Screenshots/04_recommendations.png) |

---

## Business problem

Revenue cycle teams need to know, quickly:

- How much are we billing, collecting and writing off?
- Why are claims denied, and which payers deny the most?
- How long does it take to get paid?    
- Where is money stuck in A/R, and how much is at risk of missing the timely filing deadline?
- Which denials were preventable, and how well do appeals recover revenue?

This dashboard answers those questions across four pages.

---

## Data

The dataset covers **6,000 claims** with encounter dates from **Jan 2025 to Oct 2026** and a reporting cut-off date of **2026-10-31**. It is organized as a **star schema**:

```mermaid
erDiagram
    CLAIMS }o--|| DIM_PAYER : Payer_ID
    CLAIMS }o--|| DIM_FACILITY : Facility_ID
    CLAIMS }o--|| DIM_DEPARTMENT : Department
    CLAIMS }o--|| DIM_PROVIDER : Provider_ID
    CLAIMS }o--|| DIM_PROCEDURE : Procedure_Code
    CLAIMS }o--|| DIM_DIAGNOSIS : Diagnosis_Code
    CLAIMS }o--|| DIM_DENIAL : Denial_Reason
    CLAIMS }o--|| DIM_MEMBER : Member_ID
    CLAIMS }o--|| DIM_DATE : Encounter_Date
```

- **Fact table:** `Claims` (one row per claim) with billed, allowed, paid, adjustment, write-off and open A/R amounts, plus status, denial, appeal and date fields.
- **Dimensions:** payer, facility, department, provider, procedure (CPT), diagnosis (ICD-10), denial reason (with CARC code, category and preventable flag), member and date.
- **Money always reconciles:**
  `Billed = Payer Paid + Patient Paid + Contractual Adjustment + Write-Off + Outstanding A/R`

**Built-in scenarios (by design, to practice finding root causes):**
1. A large commercial payer starts denying more authorizations for Oncology and Orthopedics from March 2026.
2. One clinic has weaker eligibility verification.
3. Some payers pay more slowly than others.
4. One payer challenges medical necessity on Emergency visits.

The full column list is in [`docs/data_dictionary.md`](docs/data_dictionary.md).

---

## Key metrics (KPIs)

| KPI | Definition |
|---|---|
| **Denial Rate** | Claims with a first-pass denial ÷ insured claims |
| **Preventable Denial %** | Denials flagged as preventable ÷ all denials |
| **Appeal Success Rate** | Overturned ÷ (Overturned + Upheld) |
| **Net Collection Rate** | Paid ÷ (Billed − Contractual Adjustments), closed accounts only |
| **Gross Collection Rate** | Paid ÷ Billed |
| **Avg Days to Payment** | Average days from submission to first payer payment |
| **Open A/R** | Sum of outstanding balances (payer + patient) |
| **% A/R Over 90 Days** | A/R in the 91-120 and 120+ buckets ÷ Open A/R |
| **A/R at Timely-Filing Risk** | Open A/R on claims past the payer's filing deadline |
| **Write-Offs** | Revenue lost to unrecovered denials, underpayments and bad debt |

Example DAX:

```DAX
Denial Rate =
DIVIDE(
    CALCULATE(COUNTROWS(Claims), Claims[Denial_Reason] <> BLANK()),
    CALCULATE(COUNTROWS(Claims), Dim_Payer[Payer_Type] <> "Self-pay")
)

Net Collection Rate =
CALCULATE(
    DIVIDE(
        SUM(Claims[Payer_Paid_USD]) + SUM(Claims[Patient_Paid_USD]),
        SUM(Claims[Billed_USD]) - SUM(Claims[Contractual_Adjustment_USD])
    ),
    Claims[Account_Status] = "Closed"
)

Appeal Success Rate =
DIVIDE(
    CALCULATE(COUNTROWS(Claims), Claims[Appeal_Outcome] = "Overturned"),
    CALCULATE(COUNTROWS(Claims), Claims[Appeal_Outcome] IN {"Overturned", "Upheld"})
)
```

**Headline results (v1.0.0 dataset):**

| Metric | Value |
|---|---|
| Total claims | 6,000 |
| Total billed | $3.18M |
| Open A/R | $211,868.70 |
| Write-offs | $155,689.83 |
| Denial rate | 11.3% |
| Net collection rate | 90.4% |
| Appeal success rate | 63.3% |
| Avg days to payment | 26.8 |
| % A/R over 90 days | 13.8% |

---

## Dashboard pages

1. **Executive Summary:** KPI cards, monthly trend, payer comparison and filters (year, payer type, facility).
2. **Denials:** Pareto of denial reasons, denial rate by payer, payer × reason matrix, appeal outcomes.
3. **A/R Aging:** open A/R by age bucket and by payer, top accounts, timely-filing risk.
4. **Recommendations:** findings and recommended actions.

---

## Key findings

1. **UnitedHealthcare denies 17.7% of claims vs. 11.3% overall, driven by authorization denials in Oncology and Orthopedics.** Its denial rate in those two departments is 33.3% and 31.6%. Authorization denials reach 19.8% of its Oncology/Orthopedics claims, vs. 5.7% across all payers in those departments.
2. **Front-end problems cause most of the lost revenue, and most of it is preventable.** Authorization and eligibility denials account for 38% of denied dollars ($108.8K of $288.4K), and 84.9% of all denials are preventable. 55% of authorization denials occur in Oncology and Orthopedics, and Managed Medicaid generates 45% of eligibility denials.
3. **Recoverable revenue is written off without an appeal.** 160 denials went unappealed and were written off ($39.5K), while 63.3% of appealed denials are overturned (93% for modifier errors). Denial write-offs ($80.1K) plus patient bad debt ($55.8K) make up 87% of all write-offs.

## Recommendations

1. **Verify prior authorization before scheduling.** Owner: Front-end / Scheduling, starting with Oncology, Orthopedics and UnitedHealthcare. Impact: $59.3K of denied charges at stake (141 denials).
2. **Validate eligibility at registration and again 48 hours before the visit.** Owner: Registration / Access, focused on Managed Medicaid and Riverside Clinic (4.6% eligibility denials vs. 1.2%-2.5% at the other facilities). Impact: $49.5K at stake (105 denials).
3. **Appeal every denial with an overturn rate above 60%.** Owner: Denials / Appeals, starting with modifier, coordination-of-benefits and provider-data denials. Impact: up to about $25.0K recoverable (the $39.5K unappealed write-offs × the 63.3% overturn rate).

See the Recommendations tab for all seven actions.

---

## Tools

- **Power BI Desktop:** data modeling, DAX, visuals
- **Excel:** source workbook and validation sheet with live formulas
- **Python (pandas, numpy, openpyxl):** synthetic data generator
- **Git / GitHub:** version control and documentation

For the durable project purpose, design principles, data-quality rules and lessons from prior work, see [Project Memory](docs/project_memory.md).

---

## Repository structure

```
rcm-analytics-dashboard/
├── README.md
├── CHANGELOG.md
├── data/
│   ├── RCM_Claims_Dataset.xlsx
│   └── claims_flat.csv
├── scripts/
│   └── rcm_dataset.py
├── powerbi/
│   └── RCM_Dashboard.pbip
└── docs/
    ├── screenshots/
    ├── data_dictionary.md
    └── lessons_learned.md
```

---

## How to reproduce

1. Install Python 3 and run `pip install pandas numpy openpyxl`.
2. Generate the data: `python scripts/rcm_dataset.py out`
3. Open the generated workbook in Excel and save it once, so the formula columns store their values.
4. Open `powerbi/RCM_Dashboard.pbip` in Power BI Desktop and point the data source to the workbook.
5. Compare the dashboard cards with the **Validation** sheet in the workbook.

---

## Lessons learned

1. **Validate the data before building on it.** My first dataset (v6) looked fine at a glance, but checking it against RCM benchmarks showed problems: 96% of open claims were over 90 days old, Self-Pay claims carried payer denial reasons, and every denial had the same reason. I rebuilt it as v7 (6,000 synthetic claims, star schema, reproducible Python generator) so the KPIs behave like real revenue cycle data.
2. **Validate the measures, not just the data.** Clean data can still produce wrong KPIs. I reconciled Denial Rate against the raw claims (596 denied ÷ 5,289 insured claims = 11.3%) and documented why Self-Pay is excluded from the denominator.
3. **In DAX, the measure and the visual must agree.** My Pareto charts first showed a line that didn't end at 100%, then one that dipped. The causes were mismatched axis ranges and a cumulative measure that ranked by claim count while the bars showed dollars. When I shortened the labels with a calculated column, I also had to point `ALLSELECTED` at that same column.
4. **A good dashboard tells people what to do, not just what happened.** Each finding ends in an action with an owner and a dollar impact, for example appealing denials with an overturn rate above 60%.
5. **Be honest about estimates.** The $25.0K recoverable figure assumes unappealed denials would be overturned at the average rate, so I label it as an upper estimate.
6. **Treat the repository as part of the product.** I learned to use relative image paths (GitHub is case-sensitive), commit in small logical steps, and tag the release (v1.0).
---

## Roadmap

- # Roadmap

**V2 focus:** deeper analysis on the same dataset. 

### V1.1 – Polish
- [ ] Dynamic chart titles that update with the slicers
- [ ] Data dictionary and KPI definitions file

### V2.0 – SQL layer
- [ ] Load the star schema into a SQL database (SQLite or PostgreSQL)
- [ ] Rewrite the core KPIs as SQL queries (denial rate, net collection rate, A/R aging, days to payment)
- [ ] Build the Pareto analysis with window functions and CTEs
- [ ] Connect Power BI to SQL views instead of the Excel file

### V2.1 – Automation
- [ ] Python pipeline: regenerate the data, run automated data-quality checks, and export the results
- [ ] Turn the workbook's validation checks into automated tests that fail loudly
- [ ] Scheduled runs (Windows Task Scheduler or GitHub Actions) that publish a refreshed validation report

### V2.2 – Trends and approximations
- [ ] Denial rate trend with seasonality and a maturity-adjusted view (recent months are still incomplete)
- [ ] Short-term forecasts for denial rate, collections and open A/R (moving average and exponential smoothing)
- [ ] Expected collections on open A/R by aging bucket
- [ ] Better recoverable-revenue estimate: apply each denial reason's own overturn rate

### V2.3 – Prevention
- [ ] Denial risk score (logistic regression or decision tree) using only information known before submission
- [ ] Prioritized work queues: high-risk claims before submission, and claims nearing the timely-filing deadline
- [ ] What-if scenario in Power BI: "if authorization denials fall by X%, the impact is $Y"
- [ ] Pre-submission rule checks written in SQL

---

## About

Built by Cristhian Caicedo, Revenue Cycle Management specialist.
[LinkedIn] www.linkedin.com/in/christian-caicedo-4634b2278 · [Email] ccris_2011@hotmail.com
