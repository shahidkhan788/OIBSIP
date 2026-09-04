# Wine Quality Classification

Predicting wine quality from physicochemical properties using classical machine learning. Combines the UCI red and white wine datasets, engineers a binary quality target, and trains and compares three classifiers — Random Forest, SGD, and SVC — to identify the best-performing model. Built with Python (pandas, numpy, scikit-learn, seaborn, matplotlib).

## Overview

| | |
|---|---|
| Datasets | `winequality-red.csv` (1,599 samples), `winequality-white.csv` (4,898 samples) |
| Combined records | 6,497 |
| Features | 11 physicochemical properties + wine type |
| Target | Quality score (3–9), engineered into binary `good`/`bad` |
| Models compared | Random Forest, SGD Classifier, SVC |
| Best model | **Random Forest** — 88.3% accuracy, 0.81 macro F1 |
| Tools | Python, pandas, numpy, scikit-learn, seaborn, matplotlib |

## Dataset

Each row represents one wine sample with 11 physicochemical measurements plus a quality score, sourced from the UCI Wine Quality dataset (Portuguese "Vinho Verde" red and white variants):

| Feature | | Feature | |
|---|---|---|---|
| Fixed acidity | Chlorides | Density | Sulphates |
| Volatile acidity | Free sulfur dioxide | pH | Alcohol |
| Citric acid | Total sulfur dioxide | Residual sugar | `quality` (target, 3–9) |

A `wine_type` column (red/white) is added when the two datasets are combined.

## Methodology

1. **Load & combine** — read both semicolon-delimited CSVs, tag each with `wine_type`, and concatenate into a single dataframe
2. **Data quality check** — inspect structure, dtypes, summary statistics, and confirm no missing values or unwanted duplicates
3. **Exploratory Data Analysis**
   - Distribution of quality scores by wine type
   - Histograms for all 11 physicochemical features
   - Correlation heatmap across features and quality
   - Boxplots of the top correlated features against quality score
4. **Class imbalance analysis** — the raw 7-class `quality` target is heavily skewed (scores 5–6 account for ~77% of samples), which is impractical for reliable multi-class classification
5. **Feature engineering** — bin `quality` into:
   - **Binary target** (`quality_binary`): `good` (≥ 7) vs `bad` (≤ 6) — used for modeling
   - **3-class target** (`quality_3class`): `low` / `medium` / `high` — for exploratory comparison
   - `wine_type` label-encoded as a numeric feature
6. **Stratified train/test split** — 80/20 split preserving the `good`/`bad` class ratio (~80% bad / ~20% good in both sets)
7. **Feature scaling** — `StandardScaler` applied uniformly across all three models for a fair comparison
8. **Model training** — Random Forest, SGD (log-loss), and SVC (RBF kernel), all with `class_weight="balanced"` to counter the class imbalance
9. **Evaluation** — accuracy, precision/recall/F1 (per class and macro-averaged), and confusion matrices
10. **Feature importance** — extracted from the Random Forest model
11. **Model comparison** — side-by-side accuracy and macro F1 across all three classifiers

## Key Findings

- The raw quality target is dominated by scores 5 and 6 (**76.6%** of samples combined); scores 3 and 9 make up less than 1% combined — motivating the binary `good`/`bad` reframing
- **Alcohol** has the strongest correlation with quality (**+0.44**), followed by density (−0.31), volatile acidity (−0.27), and chlorides (−0.20)
- After stratified splitting, both train and test sets preserve an **~80% bad / ~20% good** class balance (5,197 train / 1,300 test samples)

### Model Comparison

| Model | Accuracy | Precision (good) | Recall (good) | F1 (good) | Macro F1 |
|---|---|---|---|---|---|
| **Random Forest** | **0.883** | **0.711** | 0.684 | **0.697** | **0.812** |
| SVC | 0.735 | 0.414 | **0.832** | 0.553 | 0.683 |
| SGD Classifier | 0.670 | 0.349 | 0.777 | 0.481 | 0.620 |

**Random Forest is the best-performing and most suitable model for deployment.** It achieves the highest accuracy and macro F1-score, balancing performance across both classes far better than SGD or SVC — which trade away precision on the minority `good` class for higher recall. Random Forest also naturally handles the non-linear relationships between chemical properties and quality without requiring the class-weighted trade-offs that hurt SGD and SVC's precision.

## Project Structure

```
DataAnalytics-L1-WineQualityPrediction/
├── DataAnalytics-L2-WineQualityPrediction.ipynb   # Full analysis & modeling notebook
├── data/
│   ├── winequality-red.csv                        # Red wine samples (UCI dataset)
│   └── winequality-white.csv                       # White wine samples (UCI dataset)
└── report/
    └── Wine_Quality_Classification_Report.pdf       # Exported analysis report
```

## Usage

1. Clone the repository and navigate to this folder
2. Install dependencies:
   ```
   pip install pandas numpy scikit-learn seaborn matplotlib jupyter
   ```
3. Open and run `DataAnalytics-L2-WineQualityPrediction.ipynb` in Jupyter Notebook/Lab (update the CSV paths in the data-loading cell to point to `data/winequality-red.csv` and `data/winequality-white.csv` if needed)

## Report

Full analysis, evaluation, and visualizations: [`Wine_Quality_Classification_Report.pdf`](./report/Wine_Quality_Classification_Report.pdf)

---

*Task 3 of the Data Analytics Internship at [Oasis Infobyte](https://oasisinfobyte.com) (OIBSIP).*
