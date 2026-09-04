# Exploratory Data Analysis: Retail Sales

Exploratory Data Analysis of customer shopping transactions from Turkish shopping malls, built with Python (Pandas, Matplotlib, Seaborn). The project cleans raw transaction data and analyzes sales trends, customer demographics, product performance, and payment behavior to surface actionable business recommendations.

## Overview

| | |
|---|---|
| Dataset | `customer_shopping_data.csv` |
| Records | 99,457 transactions |
| Columns | 10 |
| Date range | Jan 2021 – Sep 2022 |
| Product categories | 8 |
| Tools | Python, Pandas, Matplotlib, Seaborn, Jupyter |

## Dataset

Each row is a single invoice line item with the following fields:

| Column | Description |
|---|---|
| `invoice_no` | Unique invoice identifier |
| `customer_id` | Unique customer identifier |
| `gender` | Customer gender |
| `age` | Customer age |
| `category` | Product category (Clothing, Cosmetics, Food & Beverage, Toys, Shoes, Souvenir, Technology, Books) |
| `quantity` | Units purchased |
| `price` | Transaction value |
| `payment_method` | Cash, Credit Card, or Debit Card |
| `invoice_date` | Date of purchase |
| `shopping_mall` | Mall where the purchase was made |

## Methodology

1. **Data loading & inspection** — load the CSV, review shape, dtypes, summary statistics, and missing values
2. **Data cleaning**
   - Parse `invoice_date` to datetime (`dd/mm/yyyy`)
   - Impute missing `age` with the median and missing `gender` with the mode
   - Remove duplicate records
   - Bin `age` into seven groups (`<18`, `18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65+`) for demographic analysis
3. **Sales trend analysis** — monthly and quarterly revenue trends via resampling
4. **Customer demographic analysis** — total and average sales by age group; gender breakdown
5. **Product performance analysis** — top 10 best-selling categories by quantity; revenue by category
6. **Correlation analysis** — heatmap of numeric fields (`age`, `quantity`, `price`)
7. **Payment behavior analysis** — total sales by payment method

## Key Findings

- Monthly sales fluctuate over the period, peaking in **August 2021**
- **October 2021 – January 2022** was the strongest quarter for revenue
- The **35–44** age group is both the largest customer segment and has the highest average transaction value
- **Female** customers make up the majority of the customer base
- **Clothing** is the top category by both quantity sold and total revenue
- `quantity` and `price` show the strongest positive correlation among numeric fields
- **Cash** generates the highest total sales by payment method; **Debit Card** the lowest

## Business Recommendations

1. **Prioritize high-value segments** — target the 35–44 age group with personalized offers and loyalty rewards, given its highest average transaction value
2. **Optimize inventory** — maintain strong stock levels for top categories (Clothing, Cosmetics, Food & Beverage) using historical trends to forecast demand
3. **Invest further in Clothing** — the top revenue category is a strong candidate for bundling, cross-selling, and targeted promotions
4. **Plan for seasonal peaks** — ramp up inventory, staffing, and marketing ahead of high-demand periods like August
5. **Investigate underperforming segments** — test discounts or different marketing approaches for lower-performing customer segments and categories

## Project Structure

```
DataAnalytics-L1-EDARetailSales/
├── DataAnalytics-L1-EdaRetailSales.ipynb   # Full analysis notebook
├── data/
│   └── customer_shopping_data.csv          # Raw dataset
└── report/
    └── Retail_Sales_EDA_Report.pdf         # Exported analysis report
```

## Usage

1. Clone the repository and navigate to this folder
2. Install dependencies:
   ```
   pip install pandas matplotlib seaborn jupyter
   ```
3. Open and run `DataAnalytics-L1-EdaRetailSales.ipynb` in Jupyter Notebook/Lab (update the CSV path in the first code cell to point to `data/customer_shopping_data.csv` if needed)

## Report

Full analysis and visualizations: [`Retail_Sales_EDA_Report.pdf`](./report/Retail_Sales_EDA_Report.pdf)

---

*Task 2 of the Data Analytics Internship at [Oasis Infobyte](https://oasisinfobyte.com) (OIBSIP).*
