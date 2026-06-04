# 💳 Loan Default Analytics — Power BI Dashboard

An end-to-end data analytics project analyzing loan default risk across borrower demographics, financial profiles, and loan attributes. Built with **Power BI** for visualization, **SQL** for data transformation, and **Excel** for pre-processing — with a structured **Power BI Dataflow** pipeline at its core.

---

## 📊 Project Overview

This dashboard analyses **255,347 loan records** to uncover patterns in default behavior. It explores how factors like credit score, income, employment type, loan purpose, and DTI ratio influence default rates — with Year-over-Year trend tracking and advanced DAX measures for deep financial insight.

**Default Rate:** ~11.6% (29,653 defaults out of 255,347 loans)

---

## 🗂️ Repository Structure

```
├── Power BI Loan Default and Data Flow Project.pbix
    # Power BI report + Dataflow
├── Loan_default.csv                    # Source dataset (255,347 records)
└── README.md
```

---

## 📁 Dataset — [Loan_default.csv](https://drive.google.com/file/d/1LxdlX7Yh6IrifvobCMpdk9i0jH-raSqF/view?usp=drive_link)

| Column | Type | Description |
|---|---|---|
| `LoanID` | String | Unique loan identifier |
| `Age` | Integer | Borrower age (18–69) |
| `Income` | Integer | Annual income ($15K–$150K) |
| `LoanAmount` | Integer | Loan amount ($5K–$250K) |
| `CreditScore` | Integer | Credit score (300–849) |
| `MonthsEmployed` | Integer | Months at current employer |
| `NumCreditLines` | Integer | Number of active credit lines |
| `InterestRate` | Float | Loan interest rate (2%–25%) |
| `LoanTerm` | Integer | Loan term in months (12, 24, 36, 48, 60) |
| `DTIRatio` | Float | Debt-to-income ratio (0.10–0.90) |
| `Education` | String | High School, Bachelor's, Master's, PhD |
| `EmploymentType` | String | Full-time, Part-time, Self-employed, Unemployed |
| `MaritalStatus` | String | Single, Married, Divorced |
| `HasMortgage` | String | Yes / No |
| `HasDependents` | String | Yes / No |
| `LoanPurpose` | String | Auto, Business, Education, Home, Other |
| `HasCoSigner` | String | Yes / No |
| `Default` | Integer | Target variable — 1 = Defaulted, 0 = No Default |
| `Loan Date` | Date | Loan origination date (DD/MM/YYYY) |

**Dataset Summary:**
- 255,347 records
- 11.6% overall default rate
- Loan amounts: avg $127,579 (range $5K–$250K)
- Credit scores: avg 574 (range 300–849)
- Interest rates: avg 13.49% (range 2%–25%)

---

## 🏗️ Data Flow Architecture

```
Loan_default.csv  ──►  Excel (Pre-processing)
                               │
                               ▼
                        SQL (Transformations)
                        - Filtering & cleaning
                        - Aggregations
                        - Date formatting
                               │
                               ▼
                   Power BI Dataflow (ETL Layer)
                   - Data ingestion
                   - Power Query transformations
                   - Scheduled refresh
                               │
                               ▼
                    Power BI Semantic Model
                    - DAX Measures
                    - Relationships
                    - Calculated Columns
                               │
                               ▼
                   Interactive Power BI Dashboard
```

---

## 🛠️ Tools Used

| Tool | Role |
|---|---|
| **Power BI Desktop** | Dashboard design, data modelling, DAX measures |
| **Power BI Dataflow** | ETL pipeline — ingestion, transformation, refresh scheduling |
| **SQL** | Data querying, filtering, aggregation, and transformation |
| **Excel** | Initial data exploration, pre-processing, and staging |

---

## 🧮 DAX Measures

### Aggregation & Filtering
```dax
-- Filtered loan totals, excluding blanks
Total Defaulted Amount = SUMX(FILTER(LoanData, NOT(ISBLANK(LoanData[Default]))), LoanData[LoanAmount])
```

```dax
-- Average loan amount excluding category context
Avg Loan (All Segments) = CALCULATE(AVERAGE(LoanData[LoanAmount]), ALLEXCEPT(LoanData, LoanData[LoanPurpose]))
```

```dax
-- Default rate across all filtered rows
Default Rate = DIVIDE(CALCULATE(COUNTROWS(LoanData), FILTER(LoanData, LoanData[Default] = 1)), COUNTROWS(ALL(LoanData)))
```

### SWITCH Function
```dax
-- Dynamic risk tier labelling
Risk Tier =
SWITCH(TRUE(),
    LoanData[CreditScore] >= 700, "Low Risk",
    LoanData[CreditScore] >= 500, "Medium Risk",
    "High Risk"
)
```

### Year-over-Year (YOY) Measures
```dax
-- YOY change in default loan count
YOY Default Loans Change =
DIVIDE(
    [Total Defaults] - CALCULATE([Total Defaults], DATEADD('Date'[Date], -1, YEAR)),
    CALCULATE([Total Defaults], DATEADD('Date'[Date], -1, YEAR))
)
```

```dax
-- YOY change in total loan amount
YOY Loan Amount Change =
DIVIDE(
    [Total Loan Amount] - CALCULATE([Total Loan Amount], DATEADD('Date'[Date], -1, YEAR)),
    CALCULATE([Total Loan Amount], DATEADD('Date'[Date], -1, YEAR))
)
```

### Statistical Measures
```dax
-- Weighted average interest rate
Weighted Avg Interest =
CALCULATE(AVERAGEX(LoanData, LoanData[InterestRate]), SUM(LoanData[LoanAmount]))
```

```dax
-- Median loan amount across segments
Median Loan Amount = MEDIANX(LoanData, LoanData[LoanAmount])
```

```dax
-- Average credit score per segment, excluding overall filter context
Avg Credit Score by Segment =
CALCULATE(
    AVERAGE(LoanData[CreditScore]),
    AVERAGEX(VALUES(LoanData[EmploymentType]), LoanData[CreditScore])
)
```

### Full DAX Function Reference

| DAX Function | Used For |
|---|---|
| `SUMX` | Row-by-row loan amount aggregation |
| `FILTER` | Conditional row filtering |
| `NOT`, `ISBLANK` | Excluding null/blank default records |
| `CALCULATE` | Context modification for measures |
| `AVERAGE`, `AVERAGEX` | Mean calculations across segments |
| `ALLEXCEPT`, `ALL` | Removing filter context selectively |
| `COUNTROWS` | Counting defaults and loan records |
| `DIVIDE` | Safe division for rate calculations |
| `SWITCH` | Dynamic risk tier classification |
| `DATEADD` | YOY time intelligence |
| `MEDIANX` | Median loan amount |
| `VALUES` | Distinct value iteration |

---

## 📈 Dashboard Highlights

- **Default Rate Overview** — Overall and segmented default rate KPIs
- **YOY Trends** — Year-over-Year change in defaults and loan volumes
- **Risk Segmentation** — Default rates by credit score tier, DTI ratio, and employment type
- **Loan Purpose Analysis** — Default distribution across Auto, Business, Education, Home, Other
- **Demographic Breakdown** — Age, marital status, education, and co-signer impact on defaults
- **Interest Rate vs. Default** — Correlation between rate bands and default likelihood
- **Median & Average Loan Metrics** — Statistical distribution of loan amounts by segment

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/)
- SQL Server / any SQL client (for pipeline replication)
- Microsoft Excel

### Steps
1. Clone this repository
2. Open [Power BI File](https://app.powerbi.com/groups/8ff4d79e-b92a-4bbe-8f18-f0c952a03be0/dataflows/61872928-1a7a-4cc9-b4a2-46d186e4ead4?experience=power-bi) in Power BI Desktop
3. If prompted, update the data source path to point to `Loan_default.csv`
4. Refresh the dataset — all DAX measures and visuals will populate automatically

---

## 📌 Notes

- The `Default` column is binary: `1` = defaulted, `0` = repaid
- Loan dates span multiple years, enabling full YOY time intelligence
- DTI Ratio ranges from 0.10 to 0.90 — used as a key risk predictor
- Power BI Dataflow handles all ETL, keeping the `.pbix` file clean and refresh-ready

---

## 📄 License

This project is for educational and portfolio purposes.
