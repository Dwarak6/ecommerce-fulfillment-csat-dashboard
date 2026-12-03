# E-Commerce Fulfillment & CSAT Dashboard

An Excel dashboard analysing 2,400 e-commerce orders from January to March 2025. It tracks sales volume, product and channel performance, customer demographics, delivery speed, and customer satisfaction (CSAT).

## Headline KPIs

| KPI | Value |
|---|---|
| Total orders | 2,400 |
| Total quantity | 11,997 units |
| Total amount | $649,019.80 |
| Average customer rating (CSAT, 1–5) | 3.96 |
| Average days to deliver | 2.3 |

## Questions the dashboard answers

- How has volume and revenue trended over the last 13 weeks?
- How do customers prefer to buy (order channel)?
- How many units do customers buy per order?
- Which products are most popular, and how does that split by gender?
- What is the overall gender split of customers?
- Where do customers live (state and county)?
- How long does it take to ship orders?
- How happy are customers (rating distribution)?

## Workbook structure

| Sheet | Purpose |
|---|---|
| `Dashboard` | Main view: KPI tiles, 13-week trend chart, product popularity by gender, channel-by-gender heatmap |
| `Questions & KPIs` | Lists the business questions and KPI definitions |
| `Data` | Raw order-level table (2,400 rows, 15 columns) that every chart and pivot uses |
| `pivot` | Pivot tables summarising the data |
| `kpis` | KPI calculation sheet |
| `Logo & Colors` | Brand palette and number-format conventions used in the dashboard |

## Data dictionary (`Data` sheet)

| Column | Description |
|---|---|
| TX ID | Unique transaction ID |
| Product | Product name (20 distinct products) |
| Quantity | Units in the order |
| Unit Price | Price per unit |
| Amount | Quantity × Unit Price |
| Order Date / Ship Date | Order and shipment dates |
| Customer Gender | F, M, O, or blank (shown as Unknown) |
| Order Mode | Channel: App, Website, Target.com, Partner App, Instagram |
| Rating C | Customer satisfaction rating, 1 (low) to 5 (high) |
| State / County | Customer location (all orders are in California, across 58 counties) |
| Days to Deliver | Ship-to-delivery time in days |
| Weeknum | Week number used for trend charts |
| Gender Value | Readable gender label |

## Screenshots

![Dashboard preview](screenshots/dashboard-preview.png)

The preview above was rendered with LibreOffice, so some charts and slicers may look different from Excel. Replace it with a screenshot taken in Excel when possible.

## How to use

1. Open `ecommerce-fulfillment-csat-dashboard.xlsx` in Microsoft Excel (2010 or later; slicers need 2010+).
2. Start on the `Dashboard` sheet.
3. To update the analysis, add or edit rows in `Data`, then refresh the pivot tables (Data → Refresh All).

## Notes

- Currency: the source file was built with a locale that displays some amounts in ₹ and others in $. Check the currency format before sharing results.
- Original dashboard design and colour scheme are based on a public Excel dashboard tutorial. Credit to the original author if you publish this.
