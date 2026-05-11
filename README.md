# SaaS Customer Churn Analysis

## What This Project Is About
A end-to-end churn analysis for a SaaS business using SQL and Python.
The core question: **Who is churning, which plans are most at risk, and how much revenue is being lost?**

Every subscription business faces churn. This project breaks it down with real data.

---

## Key Findings
- Overall churn rate sits around 30% — significant revenue impact
- Basic plan customers churn at the highest rate
- Churned customers had a lower avg monthly fee — suggesting price isn't the main retention driver
- Churn spikes at specific months — pointing to onboarding or contract renewal issues

---

## Tools Used
- **SQL** — querying and aggregating data across 3 tables (customers, revenue, subscriptions)
- **Python** — data cleaning and visualizations (Pandas, Matplotlib)
- **Tableau** — interactive dashboard

---

## SQL Queries Cover
- Active vs churned customer count
- Churn rate by plan type
- Revenue lost per plan
- Avg monthly fee comparison
- Monthly churn trend

---

## Dataset
3 tables — customers, revenue, subscriptions
1000 customers, real SaaS subscription structure

---

## Project Structure
saas-churn-analysis/
│
├── data/
│   ├── customers.csv
│   ├── revenue.csv
│   ├── subscriptions.csv
│   └── saas_churn_clean.csv
│
├── visuals/
│   ├── churn_overview.png
│   ├── churn_by_plan.png
│   ├── revenue_lost.png
│   ├── churn_trend.png
│   └── avg_fee_comparison.png
│
├── saas_churn_analysis.ipynb
└── README.md

---

## Tableau Dashboard
📊 Tableau dashboard file included — open `saas_churn_analysis.twb` in Tableau Public

---

## Insights That Surprised Me
- Revenue loss is concentrated in Basic plan despite it being the cheapest — volume matters
- Churn isn't random — it clusters around specific months suggesting a pattern
- Acquisition cost doesn't differ much between active and churned — money spent acquiring churned customers is simply lost
