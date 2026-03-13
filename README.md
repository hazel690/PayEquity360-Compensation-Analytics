# PayEquity360 – Compensation & Pay Gap Analytics

![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Power%20BI-blue)
![Dataset](https://img.shields.io/badge/Dataset-Glassdoor%20Pay%20Gap-green)
![Records](https://img.shields.io/badge/Records-1%2C000%20Employees-orange)
![Domain](https://img.shields.io/badge/Domain-HR%20Analytics-purple)

---

## 📌 Project Overview

PayEquity360 is an end-to-end HR analytics project that analyzes compensation data from **1,000 real employees** (Glassdoor Gender Pay Gap dataset) to uncover pay disparities across gender, department, job title, seniority, and education level.

The project was built entirely using **Microsoft Excel** and **Power BI** — no code, pure analytics.

---

## 🎯 Business Problem

> *"Are male and female employees being paid equally for the same work across departments and seniority levels?"*

Organizations face increasing pressure to ensure pay equity. This project simulates the kind of compensation audit an HR Analyst or People Analytics professional would conduct.

---

## 🔍 Key Findings

| Metric | Finding |
|--------|---------|
| Overall Gender Pay Gap | **9%** — men earn 9% more in base salary |
| Bonus Disparity | **0%** — bonuses are completely equal |
| Highest Risk Department | **Sales** — largest base pay gap |
| Highest Risk Level | **Principal** — gap widens at senior levels |
| Root Cause | Pay gap exists purely in **base salary**, not bonuses |

> 💡 **Key Insight:** The 0% bonus gap vs 9% base pay gap proves that compensation discrimination in this dataset is structural — embedded in base salary decisions, not performance-based bonuses.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data cleaning, KPI formulas, Pivot Tables, Dashboard |
| Power BI | Interactive visuals, DAX measures, Slicer filters |

---

## 📁 Project Structure

```
PayEquity360/
│
├── Glassdoor_Gender_Pay_Gap.xlsx        # Raw dataset (source data)
├── PayEquity360_Dashboard.xlsx          # Excel workbook (4 sheets)
│   ├── Employee Data                    # Cleaned + enriched data
│   ├── KPI Summary                      # 10 formula-driven KPIs
│   ├── Pivot Hub                        # 5 pivot analysis tables
│   └── High Risk Flags                  # Risk-flagged roles
│
├── PayEquity360.pbix                    # Power BI dashboard file
└── README.md
```

---

## 📊 Excel Workbook — 4 Sheets

### 1. Employee Data
- 1,000 rows of real employee records
- 4 derived columns added:
  - `TotalComp` = BasePay + Bonus
  - `BonusPct` = Bonus as % of BasePay
  - `SeniorityLabel` = Junior / Mid / Senior / Lead / Principal
  - `AgeBand` = Age grouped into 5 bands

### 2. KPI Summary
10 live formula-driven KPIs including:
- Total, Male & Female headcount
- Avg BasePay by gender
- **Gender Pay Gap % = 9%**
- **Bonus Gap % = 0%**

### 3. Pivot Hub
5 cross-dimensional pivot tables:
- Avg BasePay by Department × Gender
- Avg BasePay by Job Title × Gender
- Avg BasePay by Seniority × Gender
- Avg BasePay by Education × Gender
- Avg Bonus by Gender

### 4. High Risk Flags
- All 10 job titles ranked by pay gap %
- Conditional formatting: 🔴 High Risk (>10%) | 🟡 Medium (>5%) | 🟢 Low (<5%)
- Uses `AVERAGEIFS` and `IF` logic for dynamic risk flagging

---

## 📈 Power BI Dashboard

### DAX Measures Created
```
Total Employees = COUNTROWS(Table1)
Male Employees = CALCULATE(COUNTROWS(Table1), Table1[Gender] = "Male")
Female Employees = CALCULATE(COUNTROWS(Table1), Table1[Gender] = "Female")

Gender Pay Gap % = DIVIDE(
    CALCULATE(AVERAGE(Table1[BasePay]), Table1[Gender] = "Male") -
    CALCULATE(AVERAGE(Table1[BasePay]), Table1[Gender] = "Female"),
    CALCULATE(AVERAGE(Table1[BasePay]), Table1[Gender] = "Male")
)

Bonus Gap % = DIVIDE(
    CALCULATE(AVERAGE(Table1[Bonus]), Table1[Gender] = "Male") -
    CALCULATE(AVERAGE(Table1[Bonus]), Table1[Gender] = "Female"),
    CALCULATE(AVERAGE(Table1[Bonus]), Table1[Gender] = "Male")
)
```

### Visuals Built
- 📊 KPI Cards — Total Employees, Male, Female, Pay Gap %, Bonus Gap %
- 🍩 Donut Chart — Gender split (53.2% Male / 46.8% Female)
- 📊 Clustered Bar — Avg BasePay by Department & Gender
- 📊 Clustered Bar — Avg BasePay by Job Title & Gender
- 📉 Line Chart — Avg BasePay by Seniority & Gender
- 🔲 Slicer — Filter entire dashboard by Department

---

## 📂 Dataset

**Source:** [Glassdoor Gender Pay Gap Dataset – Kaggle](https://www.kaggle.com/datasets/nilimajauhari/glassdoor-analyze-gender-pay-gap)

| Column | Description |
|--------|-------------|
| JobTitle | Employee's job role |
| Gender | Male / Female |
| Age | Employee age |
| PerfEval | Performance rating (1–5) |
| Education | High School / College / Masters / PhD |
| Dept | Department |
| Seniority | Level 1–5 |
| BasePay | Annual base salary |
| Bonus | Annual bonus |

---

## 💡 Skills Demonstrated

- Advanced Excel — AVERAGEIFS, IF/AND, Pivot Tables, Conditional Formatting, KPI Dashboards
- Power BI — DAX measures, Data modeling, Interactive visuals, Slicers
- HR Analytics — Pay equity analysis, Compensation benchmarking, Risk flagging
- Data storytelling — Translating numbers into actionable HR insights

---

## 👤 Author

**Abhay Choudhary**
HR & People Analytics | Excel | Power BI | Python

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/abhay-choudhary-6b642b3b6)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/hazel690)
