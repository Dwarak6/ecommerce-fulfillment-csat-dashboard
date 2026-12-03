# Data Dictionary — E-Commerce Retail Performance, Fulfillment & CSAT

This document describes the 15 columns in the `Data` worksheet of the supplied Excel workbook. The source table is named `orders` and contains 2,400 transaction rows.

| Column | Meaning based on field name and workbook use | Notes |
|---|---|---|
| `TX ID` | Transaction identifier | 2,400 unique values in the supplied data |
| `Product` | Product associated with the transaction | 20 distinct products |
| `Quantity` | Number of units in the transaction | Numeric; total is 11,997 |
| `Unit Price` | Unit price recorded for the product | Numeric; currency is not specified |
| `Amount` | Transaction amount | Sum is 649,019.80; verify business definition before extending analysis |
| `Order Date` | Date the order was placed | 2025-01-01 to 2025-03-29 |
| `Ship Date` | Shipment date associated with the order | Some dates extend into April 2025 |
| `Customer Gender` | Recorded customer gender category | 135 blank values; observed nonblank categories include F, M and O |
| `Order Mode` | Channel or mode through which the order was placed | Five distinct values |
| `Rating C` | Customer rating field | Values range from 1 to 5; average is approximately 3.96 |
| `State` | State associated with the transaction | All records are California |
| `County` | County associated with the transaction | 58 distinct counties |
| `Days to Deliver` | Delivery duration in days | Range 0–14; average approximately 2.34 |
| `Weeknum` | Week number used in the weekly analysis | Values range from 1 to 13 |
| `Gender Value` | Expanded / display-friendly gender category used in analysis | Four distinct values; inspect its handling of blank source gender values before interpreting |

## Data quality notes

- There are 2,400 records and no blank values in the transaction ID, product, quantity, unit price, amount, order date, ship date, order mode, rating, state, county, delivery duration, week number or gender-value columns.
- `Customer Gender` has 135 blank cells.
- The `Gender Value` field has four categories. The supplied workbook appears to use this as a helper / analysis field; review its formulas or source logic before relying on its category mapping.
- The workbook does not state the currency for `Unit Price` or `Amount`.
- The `Amount` field should not automatically be interpreted as profit or net revenue. The source workbook does not provide cost, discount, tax or refund fields.
- The `Days to Deliver` field is present in the source table. Its derivation should be checked in Excel if the workbook is modified.

## Suggested validation checks

1. Confirm that `TX ID` remains unique after adding records.
2. Check that `Quantity` is a positive whole number.
3. Check that `Unit Price` and `Amount` are non-negative.
4. Compare `Amount` against `Quantity × Unit Price`, allowing for rounding if applicable.
5. Confirm that `Ship Date` is not earlier than `Order Date`.
6. Check that `Days to Deliver` agrees with the intended date-difference convention.
7. Review missing `Customer Gender` values and document the treatment used in charts.
8. Confirm that `Weeknum` is calculated consistently with the 13-week reporting period.
