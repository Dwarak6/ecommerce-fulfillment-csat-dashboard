<div align="center">

# 🛍️ E-Commerce Retail Performance, Fulfillment & CSAT Dashboard

### Turning 2,400 retail transactions into decisions about sales, products, customers, delivery and satisfaction.

[![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#)
[![Dataset](https://img.shields.io/badge/Records-2%2C400-2563EB?style=for-the-badge)](#dataset-at-a-glance)
[![Coverage](https://img.shields.io/badge/Period-Jan--Mar%202025-7C3AED?style=for-the-badge)](#dataset-at-a-glance)
[![Status](https://img.shields.io/badge/Project-Portfolio%20Ready-16A34A?style=for-the-badge)](#)

**An interactive Microsoft Excel analytics project**

[Explore the dashboard](#-dashboard-tour) · [Understand the data](#-dataset-at-a-glance) · [Read the insights](#-business-questions--analysis) · [Reproduce the project](#-how-to-use-this-project)

</div>

---

## 👋 Welcome

What can 2,400 e-commerce orders tell a business?

They can reveal which products customers purchase, how shoppers place orders, where demand is concentrated, how quickly orders are delivered, and how customers rate their experience.

This project brings those questions together in an **Excel dashboard** built around retail performance, fulfillment and customer satisfaction (CSAT). It is designed to help a business user move from a raw transaction table to a visual overview that is easier to explore and discuss.

> **The goal:** make operational and customer metrics understandable at a glance—and make it easier to ask better follow-up questions.

## 📌 Project at a glance

| Item | Description |
|---|---|
| Project | E-Commerce Retail Performance, Fulfillment & CSAT Dashboard |
| Tool | Microsoft Excel |
| Dataset | 2,400 transaction records |
| Date coverage | January 1 – March 29, 2025 (order dates) |
| Geography | California, United States |
| Main analysis areas | Sales, products, order channels, customer gender, geography, delivery and ratings |
| Workbook sheets | `Data`, `pivot`, `Questions & KPIs`, `Dashboard`, `Logo & Colors`, `kpis` |
| Intended audience | Retail managers, operations teams, customer-experience teams and data analyst recruiters |

## ✨ What this project helps answer

- **Performance:** How does order activity and sales amount change over the 13-week period?
- **Shopping behaviour:** Which order modes do customers use?
- **Product demand:** Which products contribute most to the orders and quantities?
- **Customer mix:** What does the recorded customer-gender split look like?
- **Geography:** Which California counties have the greatest order activity?
- **Fulfillment:** How many days does it take to deliver an order?
- **Customer satisfaction:** What is the average customer rating, and how does it vary over time?

## Dashboard tour

The workbook's `Dashboard` sheet contains six charts arranged to give a compact overview of the analysis. The supporting `pivot` sheet contains the summarized calculations and helper ranges used by the dashboard.

| Dashboard element | What to look for |
|---|---|
| 13-week trend | Changes in order activity and sales across the observed weeks |
| Order-mode comparison | Relative use of the available purchasing channels |
| Product comparison | Product-level demand patterns |
| Customer split | Distribution of recorded gender categories |
| Geographic view | County-level activity within California |
| Delivery and CSAT views | Fulfillment duration and customer-rating patterns |

<img width="1825" height="828" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/6918cb44-4a05-4527-96c3-c06ab59154d5" />


<details>
<summary><strong>🔎 How to explore the dashboard</strong> — click to expand</summary>

1. Open `E-Commerce Retail Performance, Fulfillment & CSAT Dashboard.xlsx` in Microsoft Excel.
2. Select the **Dashboard** worksheet.
3. Review the charts together rather than treating each chart as an isolated result.
4. Use the supporting `pivot` worksheet to inspect the summarized figures behind the visuals.
5. Open `Questions & KPIs` to see the business questions and KPI list that frame the analysis.
6. Return to `Data` when you need to inspect individual transactions.

**Tip:** If you change the source data, refresh the workbook's PivotTables and verify that chart ranges and KPI calculations still include the updated records.

</details>

## Dataset at a glance

The workbook contains **2,400 rows and 15 columns** in the `Data` worksheet.

| Measure | Observed value |
|---|---:|
| Transactions | 2,400 |
| Unique transaction IDs | 2,400 |
| Products represented | 20 |
| Order modes represented | 5 |
| Counties represented | 58 |
| States represented | 1 — California |
| Order-date range | Jan 1 – Mar 29, 2025 |
| Total quantity | 11,997 |
| Total order amount | 649,019.80 |
| Average customer rating | 3.96 / 5 |
| Average delivery duration | 2.34 days |

<img width="1920" height="729" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/60938f90-4c37-4719-b325-6769dd201649" />


<details>
<summary><strong>🧾 Important data notes</strong> — read before interpreting the numbers</summary>

- The `Customer Gender` field contains 135 blank values. The workbook also includes a `Gender Value` field with four categories; inspect its treatment before drawing conclusions about the customer mix.
- All 2,400 records are associated with California. The county analysis therefore compares counties within one state; it is not a state-to-state comparison.
- The `Amount` field is present in the source data. Its values are treated as the transaction amount in the workbook.
- The `Days to Deliver` field ranges from 0 to 14 days in the supplied data. The average is approximately 2.34 days.
- The order dates span January through March 2025. Some shipment dates extend into April 2025.
- The workbook does not provide a currency label in the data headers. The total amount is therefore shown without assuming a currency symbol.

</details>

## Business questions & analysis

The project is organized around business questions rather than a list of charts. This helps connect each visual to a decision or investigation.

| Business question | Metric / dimension | Why it matters |
|---|---|---|
| What is the 13-week performance trend? | Orders, quantity and amount by week | Helps identify movement and changes in activity |
| How do customers place orders? | Order mode | Supports channel-performance analysis |
| How many items are purchased? | Quantity per order | Helps understand basket size |
| Which products are popular? | Product and quantity / amount | Supports product planning |
| What is the customer-gender split? | Gender category | Describes the available customer mix |
| Where do customers live? | County | Shows geographic concentration within the dataset |
| How long do deliveries take? | Days to Deliver | Supports fulfillment monitoring |
| How happy are customers? | Rating C | Provides a customer-experience indicator |

### KPI definitions

- **Total Orders:** count of transaction IDs.
- **Total Quantity:** sum of the quantity field.
- **Total Amount:** sum of the amount field.
- **Average Rating:** mean of `Rating C`, on the source's 1–5 scale.
- **Average Days to Deliver:** mean of `Days to Deliver`.

## Selected observations from the supplied workbook

These figures are calculated from the workbook's `Data` sheet and provide a starting point for interpretation:

1. The dataset contains **2,400 unique transaction IDs**, so each row has a distinct transaction identifier.
2. The recorded total quantity is **11,997 items**.
3. The total of the `Amount` column is **649,019.80** (currency is not specified in the workbook).
4. The average customer rating is approximately **3.96 out of 5**.
5. The average delivery duration is approximately **2.34 days**.
6. The dataset includes **20 products, five order modes and 58 counties**.
7. **135 records have a blank `Customer Gender` value**; this should be considered when interpreting customer-segment charts.

<details>
<summary><strong> Analyst's interpretation prompts</strong> — use these in a portfolio walkthrough</summary>

- Does the order mode with the most transactions also generate the greatest total amount?
- Are the most frequently purchased products also the products with the highest sales amount?
- Do counties with higher order volumes also have higher total amounts?
- Is a shorter delivery duration associated with a higher customer rating?
- Are there particular weeks where orders and amount move in different directions?
- How should missing gender values be represented so that the customer mix is not misleading?

These are investigation prompts, not claims that the workbook has already proven a cause-and-effect relationship.

</details>

## Workbook structure

```text
E-Commerce-Retail-Analytics/
│
├── E-Commerce Retail Performance, Fulfillment & CSAT Dashboard.xlsx
├── README.md
├── DATA_DICTIONARY.md
├── PROJECT_OVERVIEW.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

| Worksheet | Purpose |
|---|---|
| `Data` | Transaction-level source data |
| `pivot` | Pivot summaries and helper calculations used for analysis |
| `Questions & KPIs` | KPI list and business questions |
| `Dashboard` | Main visual dashboard with six charts |
| `kpis` | Supporting KPI worksheet |

## Tools & techniques

**Primary tool:** Microsoft Excel

The supplied workbook uses Excel-based analysis components, including:

- Structured transaction data in an Excel table (`orders`)
- Pivot-style summary analysis and helper ranges
- KPI calculations
- Charts for comparing trends, categories and operational measures
- A dashboard worksheet that brings the visual analysis together

This repository describes the workbook as supplied. It does not claim that Python, SQL, Power BI or other tools were used to build the dashboard.

## How to use this project

### 1. Download or clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
```

Or use GitHub's **Code → Download ZIP** option.

### 2. Open the Excel workbook

Open `E-Commerce Retail Performance, Fulfillment & CSAT Dashboard.xlsx` in Microsoft Excel. For the best experience, use a desktop version of Excel that supports the workbook's charts and PivotTable features.

### 3. Explore the analysis

Start with `Dashboard`, then review `Questions & KPIs`, `pivot` and `Data` to understand how the dashboard is organized.

### 4. Validate before updating

If you add or replace records:

- Check that transaction IDs are unique.
- Check blank values and category spelling.
- Confirm that `Amount` and `Days to Deliver` are consistent with the business definitions.
- Refresh PivotTables.
- Verify KPI values and chart ranges.
- Recheck the dashboard after refresh.

## Try these analyst challenges

Use the workbook to practise explaining data—not just reading charts.

- [ ] Identify the order mode with the highest order count.
- [ ] Identify the product with the highest total quantity.
- [ ] Identify the county with the highest total amount.
- [ ] Compare weekly order volume with weekly sales amount.
- [ ] Investigate the 135 blank values in `Customer Gender`.
- [ ] Compare delivery duration with customer ratings.
- [ ] Write three evidence-based recommendations for a retail manager.

<details>
<summary><strong>🏁 Stretch challenge: make the project even stronger</strong></summary>

1. Add a clearly labelled missing / unknown gender category if appropriate, rather than silently dropping blank records.
2. Add a delivery-performance band (for example, same day, 1–2 days, 3–5 days, over 5 days) and explain the chosen thresholds.
3. Add a concise executive summary with three findings and three recommended actions.
4. Include screenshots of the dashboard in a `screenshots/` folder and embed them below.
5. Add a short methodology note explaining how each KPI is calculated.

</details>

## Dashboard screenshots

Add your own screenshots to a folder named `screenshots` in this repository. Then uncomment and update the image paths below:

<!--
### Full dashboard
![Excel dashboard](screenshots/dashboard.png)

### Supporting analysis
![Pivot analysis](screenshots/pivot-analysis.png)
-->

Screenshots should be readable, cropped to the workbook content, and free of personal information.

## Repository files

- `README.md` — project landing page and dashboard guide.
- `DATA_DICTIONARY.md` — column-by-column explanation of the source data.
- `PROJECT_OVERVIEW.md` — concise project brief, scope, KPIs and limitations.
- `CONTRIBUTING.md` — guidance for proposing improvements.
- `LICENSE` — MIT License template; update the copyright holder before publishing if you choose to use it.
- `.gitignore` — excludes common temporary and local files.

## Limitations & responsible interpretation

- The data covers one state only: California.
- The period is limited to approximately three months of 2025; it should not be treated as a full-year trend.
- The workbook contains blank values in `Customer Gender`.
- The dataset's currency is not explicitly identified.
- Descriptive patterns do not establish causation.
- Ratings and delivery duration are useful indicators, but they do not capture every part of the customer experience.
- The workbook's calculations and PivotTables should be refreshed and validated if the source data is changed.

## Future improvements

- Add slicers for date, product, order mode and county.
- Add a clear sales / order trend comparison with consistent time labels.
- Include a data-quality summary and explicit missing-value treatment.
- Add delivery SLA measures if a target delivery time is defined.
- Add a written executive summary and recommendation section.
- Add dashboard screenshots and a short demonstration GIF or video.
- Extend the analysis with Python / Pandas or SQL as a separate, documented enhancement.

## About this portfolio project

This project demonstrates an end-to-end Excel analytics workflow: understanding a transaction dataset, organizing business questions, summarizing KPIs, comparing customer and product dimensions, and presenting findings in a dashboard.

If you are reviewing this repository as a recruiter or fellow analyst, the best place to start is the **Dashboard** worksheet, followed by the `pivot` and `Data` worksheets.

---

## Author

AMBARKAR KHAJA DWARAK

Data Analytics | Excel | SQL | PowerBI | Python

Linkedin:
https://www.linkedin.com/in/dwarak-ak-118326375/


<div align="center">

**If this project was useful, consider giving the repository a ⭐**

*Built as a practical data analytics portfolio project using Microsoft Excel.*

</div>
