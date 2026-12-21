# SME Cash Flow & Receivables Intelligence

An end-to-end data analytics project focused on invoice payment behaviour, collection trends, receivables ageing, customer concentration, and business risks using Python, SQL, and Power BI.

## Project Overview

This project transforms raw invoice-level data into actionable business insights to help management understand payment performance, identify overdue receivables, monitor customer risk, and improve collection strategies.

## Dataset Overview

| Metric | Value |
|---|---:|
| Raw Records | 50,000 |
| Cleaned Records | 48,839 |
| Duplicate Records Removed | 1,161 |
| Cleared Invoices | 39,158 |
| Open Invoices | 9,681 |

## Tools & Technologies

- Python — Pandas, NumPy
- SQL — Data analysis and validation
- Power BI — Interactive dashboards
- Jupyter Notebook — Data exploration and analysis
- CSV — Processed analytical datasets

## Power BI Dashboard

The report contains six analytical pages.

### 1. Executive Overview
![Executive Overview](Executive%20Overview.png)

### 2. Monthly Trends
![Monthly Trends](Monthly%20Trends.png)

### 3. Payment Performance
![Payment Performance](Payment%20Performance.png)

### 4. Receivables & Ageing
![Receivables & Ageing](Receivables%20%26%20Ageing.png)

### 5. Customer Analysis
![Customer Analysis](Customer%20Analysis.png)

### 6. Executive Insights
![Executive Insights](Executive%20Insights.png)

## Key Business Insights

- 41.93% of cleared invoices were paid late.
- CAD late payment rate: 74.84%.
- USD late payment rate: 39.07%.
- 9,681 invoices remained open in the historical dataset.
- 9,181 open invoices were overdue using the assumed historical reference date.
- Top five CAD customers represented 73.86% of recorded customer exposure.
- Average invoice processing time was approximately 0.81 days.

## Data Quality & Validation

- 1,161 duplicate records removed.
- 3,526 negative processing-day records identified.
- 137 due-before-posting exceptions identified.
- 9,681 missing clear dates corresponding to open invoices.

## Repository Contents

All project files are currently stored in the repository root:

- `01_data_understanding.ipynb` — Analysis notebook
- `SME Cash flow.pbix` — Power BI report
- `dataset.csv` — Raw dataset
- Processed CSV files — KPI, trends, customer risk, ageing, and validation outputs
- Six PNG files — Dashboard screenshots
- `LICENSE` — Project license

## Important Analytical Limitations

- The dataset contains historical records, not live receivables.
- Ageing uses 22 May 2020 as an assumed historical reference date, not a verified current snapshot.
- CAD and USD monetary values must be analysed separately.
- Recorded amounts are exposure proxies, not verified cash receipts or confirmed collectible balances.
- Limited historical periods restrict forecasting conclusions.

## How to Explore

1. Review `01_data_understanding.ipynb` for the analysis workflow.
2. Open `SME Cash flow.pbix` using Power BI Desktop.
3. Explore the processed CSV files for underlying analytical outputs.

---

**Author:** KRISHNA  
**Focus:** Data Analytics | Business Intelligence | MIS Reporting  
**Tools:** Python | SQL | Power BI
