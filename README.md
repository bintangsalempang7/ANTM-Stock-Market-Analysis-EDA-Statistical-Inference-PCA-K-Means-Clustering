# ANTM Stock Market Analysis: EDA, Statistical Inference, PCA & K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-EDA-orange)
![Statistics](https://img.shields.io/badge/Statistical-Inference-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-PCA%20%7C%20K--Means-red)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)

## Project Overview

This project focuses on analyzing historical stock market data of **PT Aneka Tambang Tbk (ANTM)** using Python. The analysis aims to understand stock price movements, daily returns, market volatility, and trading volume characteristics.

Several analytical approaches are applied, including Exploratory Data Analysis (EDA), Statistical Inference, Principal Component Analysis (PCA), and K-Means Clustering.

The project aims to identify relationships between trading variables, examine differences in stock behavior across time periods, and discover market behavior patterns through clustering techniques.

## Dataset

The dataset used in this project is **ANTAM Stock Market**, published on Kaggle by Kitto.

- **Company:** PT Aneka Tambang Tbk (ANTM)
- **Dataset:** Historical Daily Stock Market Data
- **Observation Period:** September 29, 2005 – February 3, 2021
- **Initial Observations:** 3,808
- **Final Observations:** 3,806
- **Source:** [ANTAM Stock Market – Kaggle](https://www.kaggle.com/datasets/muhardianabasandi/antam-stock-market-by-kitto)

## Project Workflow

### 1. Data Preparation

- Checking missing values and duplicate records.
- Examining data types and date consistency.
- Identifying outliers using IQR and Z-Score methods.
- Handling missing data.
- Performing feature engineering.

### 2. Exploratory Data Analysis (EDA)

- Comprehensive descriptive statistical analysis.
- Data distribution and variability analysis.
- Correlation analysis between variables.
- Stock price and trading volume trends.
- Stock movement analysis across different time periods.

### 3. Statistical Inference

Statistical methods are applied to examine relationships and differences in stock market behavior:

- Mann-Whitney U Test.
- Kruskal-Wallis Test.
- Chi-Square Test.
- Spearman Rank Correlation.
- 95% Confidence Intervals.
- Multiple Linear Regression.

### 4. Principal Component Analysis (PCA)

PCA is used to reduce the dimensionality of seven daily trading behavior variables into four principal components.

The four components explain **83.2% of the total data variance**, providing a more compact representation of stock market behavior.

### 5. K-Means Clustering

K-Means Clustering is applied to identify groups of trading days based on stock price movements, returns, volatility, and trading volume.

The analysis identifies three distinct market behavior segments.

## Key Findings

The analysis produces several important findings:

- **Trading Volume and Price Range:** A strong positive relationship was identified between Intraday Range and Log Volume, with a Spearman correlation coefficient of 0.680.
- **Regression Analysis:** The multiple linear regression model explains approximately 64% of the variation in Intraday Range.
- **PCA:** Four principal components explain 83.2% of the total variance.
- **K-Means Clustering:** Three market behavior clusters were identified with a silhouette score of 0.466.

### Clustering Results

| Cluster | Market Behavior | Percentage |
|---|---|---:|
| Cluster 0 | Normal Trading Days | 86.0% |
| Cluster 1 | Low Activity / Zero Volume Days | 3.7% |
| Cluster 2 | Price Surge Days | 10.3% |

These findings indicate that trading volume is strongly associated with the intensity of daily price movements, while stock volatility varies across different trading periods.

## Technologies & Libraries

The project uses the following tools and Python libraries:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels
- Google Colab / Jupyter Notebook

## Repository Structure

```text
ANTM-Stock-Market-Analysis/
│
├── final_project_ANTMipynb.ipynb
├── FinalProject_EDA_672024170.pdf
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/USERNAME/ANTM-Stock-Market-Analysis.git
```

2. Navigate to the project directory:

```bash
cd ANTM-Stock-Market-Analysis
```

3. Open the Jupyter Notebook using Google Colab or Jupyter Notebook.

4. Download the dataset from Kaggle using the source link provided above.

5. Upload the dataset when prompted by the notebook.

6. Run the notebook cells sequentially to reproduce the analysis.

## Limitations

This project uses historical stock prices and trading volume data. External factors such as gold prices, nickel prices, USD/IDR exchange rates, the Jakarta Composite Index (IHSG), and corporate news are not included.

Additionally, the clustering results show moderate separation between groups, meaning some market behavior patterns still overlap.

## Author

**Anugerah Bintang Matoto Salempang**

Informatics Engineering Student  
Universitas Kristen Satya Wacana (UKSW)

## References

1. Kitto. [ANTAM Stock Market – Kaggle Dataset](https://www.kaggle.com/datasets/muhardianabasandi/antam-stock-market-by-kitto)
2. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python.
3. Jolliffe, I. T. (2002). Principal Component Analysis.
4. Virtanen, P., et al. (2020). SciPy 1.0: Fundamental Algorithms for Scientific Computing in Python.
