# OIBSIP — Data Analytics Internship

Projects completed during the **Data Analytics Internship** at [Oasis Infobyte](https://oasisinfobyte.com) (OIBSIP). Each task folder is self-contained with its own Jupyter notebook, dataset(s), an exported PDF report, and a dedicated README.

## Tasks

| # | Project | Description | Tools |
|---|---|---|---|
| 1 | [Data Cleaning: Cafe Sales](./DataAnalytics-L1-CleaningData) | Cleaning pipeline for a messy 10,000-row point-of-sale export with placeholder nulls, mixed types, and missing fields — recovering 99.7% of rows via cross-field logic instead of dropping them | Pandas, NumPy |
| 2 | [EDA on Retail Sales](./DataAnalytics-L1-EDARetailSales) | Exploratory analysis of ~99K shopping-mall transactions — sales trends, customer demographics, product performance, and payment behavior — with business recommendations | Pandas, Matplotlib, Seaborn |
| 3 | [Wine Quality Classification](./DataAnalytics-L1-WineQualityPrediction) | Predicting wine quality (`good`/`bad`) from physicochemical properties; trains and compares Random Forest, SGD, and SVC classifiers | Pandas, scikit-learn, Seaborn |

## Highlights

- **Task 1 — Data Cleaning:** Recovered 99.7% of raw records (9,974 / 10,000) using structural relationships in the data (`Total = Quantity × Price`, fixed item–price mapping) rather than dropping every row with an incomplete field
- **Task 2 — EDA Retail Sales:** Identified **Clothing** as the top revenue category and the **35–44** age group as the highest-value customer segment across 99,457 transactions
- **Task 3 — Wine Quality:** **Random Forest** achieved the best performance (88.3% accuracy, 0.81 macro F1) at classifying wines as `good` or `bad` from 11 chemical properties, with **alcohol content** the strongest single predictor

## Repository Structure

```
OIBSIP/
├── DataAnalytics-L1-CleaningData/
│   ├── DataAnalytics-L1-DataCleaning.ipynb
│   ├── data/dirty_cafe_sales.csv, cleaned_cafe_sales.csv
│   ├── report/Cafe_Sales_Data_Cleaning_Report.pdf
│   └── README.md
├── DataAnalytics-L1-EDARetailSales/
│   ├── DataAnalytics-L1-EdaRetailSales.ipynb
│   ├── data/customer_shopping_data.csv
│   ├── report/Retail_Sales_EDA_Report.pdf
│   └── README.md
├── DataAnalytics-L1-WineQualityPrediction/
│   ├── DataAnalytics-L2-WineQualityPrediction.ipynb
│   ├── data/winequality-red.csv, winequality-white.csv
│   ├── report/Wine_Quality_Classification_Report.pdf
│   └── README.md
└── README.md
```

## Getting Started

Each project runs independently in Jupyter Notebook/Lab.

```bash
git clone https://github.com/shahidkhan788/OIBSIP.git
cd OIBSIP
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Then open the notebook inside whichever task folder you're interested in. Update any hardcoded local file paths in the first code cell to point to that folder's `data/` directory before running.

## About

Completed as part of the **Oasis Infobyte Data Analytics Internship Program (OIBSIP)** — applying Python, data cleaning, exploratory data analysis, and machine learning to real-world datasets across three progressively deeper tasks.
