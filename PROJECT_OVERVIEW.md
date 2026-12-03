# Project Overview

## Project title
**E-Commerce Retail Performance, Fulfillment & CSAT Dashboard**

## Objective
Build an Excel dashboard that consolidates transaction, product, order-channel, geographic, fulfillment and customer-rating information into a single view for exploratory business analysis.

## Business context
Retail teams need to understand not only how much customers order, but also what they buy, how they place orders, where demand occurs, how quickly orders are delivered and how customers rate their experience. This workbook structures those questions around a 2,400-row transaction dataset.

## Dataset scope
- 2,400 transactions
- 15 source columns
- 20 products
- 5 order modes
- 58 counties
- California only
- Order dates from January 1 through March 29, 2025

## KPIs in the workbook
| KPI | Supplied-data result |
|---|---:|
| Total Orders | 2,400 |
| Total Quantity | 11,997 |
| Total Amount | 649,019.80 |
| Average Rating | 3.96 / 5 |
| Average Days to Deliver | 2.34 days |

Currency is not specified in the source workbook, so the total amount is shown without a currency symbol.

## Analysis areas
1. Weekly order and sales trends
2. Order-mode comparison
3. Quantity per order
4. Product performance
5. Customer-gender distribution
6. County-level geography
7. Delivery duration
8. Customer ratings / CSAT

## Workbook architecture
- `Data`: source transaction table (`orders`)
- `pivot`: summary tables and helper calculations
- `Questions & KPIs`: business questions and KPI list
- `Dashboard`: six visual charts
- `Logo & Colors`: visual design references
- `kpis`: supporting KPI worksheet

## Key observations
- There are 2,400 unique transaction IDs.
- Total quantity is 11,997.
- Total amount is 649,019.80.
- Average customer rating is approximately 3.96 / 5.
- Average delivery duration is approximately 2.34 days.
- There are 135 blank values in `Customer Gender`.
- All rows belong to California, so geographic comparisons are county-level rather than state-level.

## Limitations
- The data spans only about three months.
- Currency is not identified.
- Customer-gender data contains blanks.
- The source workbook does not contain cost, discount, refund or profit columns.
- Descriptive analysis should not be presented as proof of causation.
- KPI and chart results should be refreshed and validated after source data changes.

## Suggested next steps
- Document the treatment of missing gender values.
- Add dashboard slicers where useful.
- Define a delivery service-level target before reporting SLA compliance.
- Add a concise executive recommendation section.
- Extend the project with a separate Python / Pandas or SQL analysis if those tools are genuinely used.
