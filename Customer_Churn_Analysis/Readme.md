# Customer Churn Analysis | Power BI Dashboard

An end-to-end analytics project that explores **who is leaving, when, and what it costs the business**, then turns the findings into practical retention recommendations.



---

## Table of Contents

- [Business Problem](#business-problem)
- [Project at a Glance](#project-at-a-glance)
- [Workflow](#workflow)
- [Dataset](#dataset)
- [Dashboard Features](#dashboard-features)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Data Notes and Limitations](#data-notes-and-limitations)
- [Tools and Skills](#tools-and-skills)
- [Repository Structure](#repository-structure)
- [How to Use This Project](#how-to-use-this-project)
- [Author](#author)

---

## Business Problem

Customer churn is expensive. Every customer who leaves takes future revenue with them, and replacing them usually costs more than keeping them.

This project answers four questions:

1. How big is the churn problem, and what does it cost?
2. **Who** is churning (membership tier, product category, country)?
3. **When** do customers disengage (recency of last purchase)?
4. **What should the company do** to reduce churn and protect revenue?

---

## Project at a Glance

| Metric | Value |
|---|---|
| Total customers | ~8,000 |
| Churned customers | 715 |
| Churn rate | 8.9% |
| Revenue at risk | ~$871K |
| Average customer spend | ~$1.56K |

---

## Workflow

1. **Research:** studied how churn is measured and which signals matter.
2. **Problem definition:** framed four business questions the dashboard had to answer.
3. **Python:** loaded and explored the data and checked its structure and quality. *(Add libraries used, e.g. pandas, NumPy.)*
4. **Data cleaning:** prepared the data for analysis. *(Add specifics: duplicates removed, missing values handled, data types fixed, new columns such as recency buckets.)*
5. **Excel:** quick checks and early exploration.
6. **Power BI:** built the interactive dashboard (KPIs, slicers and six analytical visuals).
7. **Reporting:** wrote a full analysis report with insights and recommendations.

---

## Dataset

- **Source:** *(add where the data came from, or state that it is a sample or practice dataset)*
- **Size:** ~8,000 customers
- **Key fields:** `membership_tier`, `acquisition_channel`, `preferred_category`, `country`, `days_since_last_purchase`, `revenue_usd`, `total_revenue_usd`, churn flag

---

## Dashboard Features

- **5 KPI cards:** Total Customers, Churned, Churn Rate, Revenue Lost (At Risk), Avg Customer Spend
- **4 slicers:** membership tier, acquisition channel, preferred category, country
- **6 visuals:**
  - Days since last purchase by quarter
  - Churn rate by preferred category
  - Churn rate by membership tier
  - Annual revenue trend
  - Churn by recency bucket
  - Country-wise revenue at risk and churn rate

---

## Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **Gold members churn the most.** A paying tier is losing more customers than the Free tier. | Gold ~9.9% vs Free ~9.5%, Platinum ~8.2%, Silver ~7.2% |
| 2 | **Books and Automotive are the weakest categories.** | ~11.4% churn vs ~7.8% for the best categories |
| 3 | **Recency alone is a weak warning signal.** Most churners were still active. | ~64% of churned customers bought within the last 90 days |
| 4 | **Revenue is flat.** Retention is the main growth lever. | ~$0.4M per year from 2020 to 2025 |
| 5 | **Revenue at risk is concentrated.** | The US is the largest share, followed by the UK, France, India and Canada |
| 6 | **Inactivity peaks at the start and end of the year.** | Days since last purchase is highest in Q1 and rises again in Q4 |

---

## Recommendations

| Priority | Recommendation | Data proof |
|---|---|---|
| 1 | Rework the Gold tier: review benefits, pricing and renewal reminders | Highest tier churn (~9.9%) |
| 2 | Run targeted retention in Books and Automotive | Highest category churn (~11.4%) |
| 3 | Build a multi-signal churn risk score, not recency alone | ~64% of churners were recently active |
| 4 | Launch win-back campaigns for customers inactive for more than 180 days | ~35% of churners |
| 5 | Focus retention spend on the US, UK, France, India and Canada | Largest revenue-at-risk shares |
| 6 | Schedule engagement campaigns before Q1 and Q4 | Inactivity peaks in Q1 and Q4 |
| 7 | Track churn monthly by tier, category and country | Baseline: 8.9% and ~$871K at risk |

**Estimated impact:** bringing churn down from 8.9% to Silver's level (~7.2%) would save roughly 139 customers, worth about **$170K** in revenue. This is an estimate based on dashboard figures and should be validated with the full dataset.

---

## Data Notes and Limitations

- The Q2 value in the days-since-purchase chart is close to zero and needs validation.
- The category pie chart shows rates as shares of a total. A sorted bar chart would be clearer.
- The recency donut mixes churn rate and churned counts, and the 91–180 day bucket is almost empty.
- Revenue measures overlap in the annual chart and do not obviously reconcile with the KPI cards.
- 2026 is a partial year.
- The churn definition should be documented, because it affects every conclusion.

---

## Tools and Skills

| Area | Tools |
|---|---|
| Data analysis | Python *(add libraries)*, Excel |
| Visualisation | Microsoft Power BI (DAX, slicers, KPI cards, interactive visuals) |
| Skills shown | Data cleaning, exploratory analysis, dashboard design, business storytelling, recommendation writing |

---

## Repository Structure

```
customer-churn-analysis/
├── README.md
├── data/
│   ├── raw/                  # original dataset
│   └── cleaned/              # cleaned dataset
├── notebooks/
│   └── data_cleaning.ipynb   # Python cleaning and exploration
├── dashboard/
│   └── Customer_Churn_Dashboard.pbix
├── report/
│   └── Customer_Churn_Analysis_Report.pdf
└── images/
    └── dashboard.png
```

---

## How to Use This Project

1. Clone the repository: `git clone https://github.com/<your-username>/customer-churn-analysis.git`
2. Open `dashboard/Customer_Churn_Dashboard.pbix` in Power BI Desktop.
3. Use the slicers to explore churn by tier, channel, category and country.
4. Read the full write-up in `report/Customer_Churn_Analysis_Report.pdf`.

---

## Author

**Atharv Ganbavale**
Data Analyst

- LinkedIn: *(https://www.linkedin.com/in/atharv-ganbavale13/)*
- Email: *(atharvganbavale68@gmail.com)*

If you found this project useful, feedback is welcome.
