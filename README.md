# SME Cash Flow & Receivables Intelligence

An end-to-end data analytics project focused on analysing invoice payments, cash flow patterns, customer payment behaviour, receivables ageing, and business risks using Python, SQL, and Power BI.

## Project Overview

This project transforms raw invoice-level data into actionable business insights to help management understand payment performance, identify overdue receivables, monitor customer risk, and improve collection strategies.

The analysis covers invoice processing, payment delays, customer concentration, receivables ageing, and executive-level business recommendations.

## Business Objectives

- Analyse invoice payment performance.
- Identify late-paying and high-risk customers.
- Monitor open invoices and historical overdue receivables.
- Compare payment behaviour across CAD and USD.
- Analyse monthly invoice and collection trends.
- Identify customer concentration and exposure risks.
- Provide actionable business recommendations.

## Tools & Technologies

- **Python:** Pandas, NumPy
- **SQL:** Data analysis and validation
- **Power BI:** Interactive dashboards and business reporting
- **Jupyter Notebook:** Data exploration and analysis
- **Excel / CSV:** Data handling and reporting

## Dataset Overview

- Raw records: 50,000
- Cleaned records: 48,839
- Duplicate records removed: 1,161
- Currencies analysed: USD and CAD
- Open invoices: 9,681
- Cleared invoices: 39,158

## Power BI Dashboard

The dashboard contains six analytical pages:

| Page | Dashboard Section | Focus |
|---|---|---|
| 1 | Executive Overview | Overall invoice KPIs and payment summary |
| 2 | Monthly Trends | Invoice volume and collection trends |
| 3 | Payment Performance | Late, early and on-time payment behaviour |
| 4 | Receivables & Ageing | Open invoices and historical ageing |
| 5 | Customer Analysis | Customer risk and concentration |
| 6 | Executive Insights | Business priorities and recommendations |

## Key Business Insights

- 41.93% of cleared invoices were paid late.
- CAD recorded a late payment rate of 74.84%.
- USD recorded a late payment rate of 39.07%.
- 9,681 invoices remained open in the historical dataset.
- 9,181 open invoices were overdue against the assumed historical reference date.
- Top five CAD customers accounted for 73.86% of recorded customer exposure.
- Average invoice processing time was approximately 0.81 days.

## Data Quality & Validation

The analysis identified:

- 1,161 duplicate records.
- 3,526 negative processing-day records.
- 137 due-before-posting exceptions.
- 9,681 missing clear-date records, corresponding to open invoices.

These records were reviewed as part of data cleaning and validation.

## Important Analytical Limitations

- The dataset contains historical records, not live receivables.
- The ageing reference date used was 22 May 2020; it is an assumed historical reference, not a verified current snapshot date.
- CAD and USD monetary values should be analysed separately.
- Recorded amounts are treated as exposure proxies, not verified cash receipts or collectible balances.
- The dataset contains limited historical periods, so forecasting conclusions are restricted.

## Repository Structure

```text
SME-Cash-Flow-Receivables-Intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── reports/
│   ├── SME_Cash_Flow_Receivables_Intelligence.pbix
│   └── powerbi_screenshots/
│       ├── Page_1_Executive_Overview.png
│       ├── Page_2_Monthly_Trends.png
│       ├── Page_3_Payment_Performance.png
│       ├── Page_4_Receivables_Ageing.png
│       ├── Page_5_Customer_Analysis.png
│       └── Page_6_Executive_Insights.png
│
└── README.md
```

## Project Outcome

This project demonstrates practical skills in data cleaning, exploratory data analysis, SQL-based analysis, business KPI development, data validation, Power BI dashboard development, and translating analytical findings into business recommendations.

---

**Author:** KRISHNA  
**Focus:** Data Analytics | Business Intelligence | MIS Reporting  
**Tools:** Python | SQL | Power BI
