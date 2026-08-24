# Cafe Sales Data Cleaning

Data quality assessment and cleaning pipeline for `dirty_cafe_sales.csv`, a raw point-of-sale export with placeholder nulls, mixed data types, and missing categorical fields. Built with Python (pandas, numpy).

## Overview

| | |
|---|---|
| Raw records | 10,000 |
| Cleaned records | 9,974 |
| Rows dropped | 26 (0.26%) |
| Rows flagged (missing date) | 460 |
| Duplicate transactions removed | 0 |

**99.7% of original rows were retained**, thanks to cross-field recovery logic rather than dropping any row with an incomplete field.

## Data Quality Issues Found

- `'ERROR'` and `'UNKNOWN'` placeholder strings standing in for real nulls across every column, plus genuine blanks layered on top
- `Quantity`, `Price Per Unit`, and `Total Spent` stored as text instead of numeric types
- `Transaction Date` stored as text with invalid/placeholder/blank entries
- Missing or placeholder values in `Item`, `Payment Method`, and `Location`

| Column | Missing/Placeholder | % of 10,000 |
|---|---|---|
| Item | 377 | 3.8% |
| Quantity | 222 | 2.2% |
| Price Per Unit | 265 | 2.6% |
| Total Spent | 266 | 2.7% |
| Payment Method | 4,372 | 43.7% |
| Location | 5,047 | 50.5% |
| Transaction Date | 250 | 2.5% |

## Methodology

The cleaning approach exploits two structural relationships in the data instead of discarding incomplete rows outright:

1. `Total Spent = Quantity × Price Per Unit`
2. Each menu `Item` maps to one fixed `Price Per Unit`

**Pipeline steps:**

1. Normalize placeholders (`'ERROR'`, `'UNKNOWN'`, blanks) to `NaN`
2. Cast `Quantity`, `Price Per Unit`, `Total Spent` to numeric; parse `Transaction Date` to datetime
3. Recover `Item` from `Price Per Unit` where the price maps unambiguously to one item
4. Recover `Price Per Unit` from `Item` using each item's most common price
5. Cross-fill `Quantity` / `Price Per Unit` / `Total Spent` using the multiplication relationship when two of the three are known
6. Label remaining categorical gaps: `'Unknown'` for Payment Method / Location, `'Unknown Item'` for Item
7. Drop rows still missing `Quantity`, `Price Per Unit`, or `Total Spent` after recovery (26 rows)
8. Flag rows with missing `Transaction Date` via a `Date Missing` column (460 rows) rather than dropping them
9. Remove duplicate `Transaction ID`s (0 found)
10. Finalize numeric types and standardize column names to `snake_case`

## Results

### Overall Revenue
**$89,042** total across all cleaned transactions.

### Revenue by Item

| Item | Revenue |
|---|---|
| Salad | $19,075 |
| Sandwich | $13,716 |
| Smoothie | $13,344 |
| Juice | $10,515 |
| Cake | $10,404 |
| Coffee | $7,756 |
| Tea | $5,433 |
| Unknown Item | $5,214 |
| Cookie | $3,585 |

Salad, Sandwich, and Smoothie are the top three revenue drivers; Cookie generates the least revenue of any identified item.

### Revenue by Payment Method & Location

Revenue splits nearly evenly across Credit Card ($20,446), Digital Wallet ($20,405), and Cash ($20,403) — payment method doesn't appear to influence spend. In-store ($27,140) and Takeaway ($26,553) are similarly close.

A significant share of revenue has `Unknown` payment method (~28%) or `Unknown` location (~35%), reflecting a real point-of-sale data capture gap rather than a cleaning artifact — worth flagging to the data owner separately.

## Usage Notes

- Use `cleaned_cafe_sales.csv` (9,974 rows) for revenue, item-performance, and payment/location analysis.
- **Time-series analysis** should filter out the 460 rows where `date_missing` is `True`.
- The high proportion of `Unknown` values in `payment_method` and `location` reflects a source-system data collection issue and should be addressed upstream for future data quality.

## Report

Full methodology and audit trail: [`Cafe_Sales_Data_Cleaning_Report.pdf`](/.https://github.com/shahidkhan788/OIBSIP/blob/ae868fcf74a8322b9bf06998348cb460d90bd673/DataAnalytics-L1-CleaningData/report/Cafe_Sales_Data_Cleaning_Report.pdf)
