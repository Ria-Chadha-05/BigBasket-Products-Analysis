<div align="center">

# 🛒 BigBasket Product Analysis

**Exploratory Data Analysis of the BigBasket Entire Product List dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat-square)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Visualization-4C72B0?style=flat-square)](https://seaborn.pydata.org/)

[Overview](#-overview) · [Features](#-key-analysis) · [Tech Stack](#-tech-stack) · [Analysis Workflow](#-analysis-workflow) · [Visual Insights](#-visual-insights) · [Getting Started](#-getting-started) · [Key Findings](#-key-findings) · [Future Improvements](#-future-improvements)

**Dataset:** [BigBasket Entire Product List](https://www.kaggle.com/datasets/surajjha101/bigbasket-entire-product-list-28k-datapoints/data)

</div>

---

## 📌 Overview

**BigBasket Product Analysis** is an **Exploratory Data Analysis (EDA)** project built around the `BigBasket Products.csv` dataset from Kaggle.

The goal of this project is to understand the dataset structure, study patterns across product categories, brands, and prices, clean missing values, detect anomalies, and uncover meaningful relationships using statistical analysis and visual exploration.

This analysis provides a useful foundation for **retail analytics, pricing insights, inventory planning, and future machine learning models**.

---

## ✨ Key Analysis

### 🧹 Data Cleaning & Preparation
- Identified and handled missing values
- Removed unnecessary columns
- Checked dataset structure and quality
- Prepared data for analysis and visualization

### 📊 Univariate Analysis
- Distribution analysis using histograms and boxplots
- Summary statistics: mean, median, mode
- Spread measures: variance and standard deviation
- Category, brand, and price exploration

### 🔍 Bivariate Analysis
- Scatter plots for relationships between continuous variables
- Boxplots and barplots for categorical vs continuous variables
- Correlation analysis
- Comparison of pricing trends across categories and brands

### 🚨 Outlier Detection
- Boxplot-based anomaly detection
- IQR (Interquartile Range) method
- Statistical techniques to identify extreme values
- Removal of outliers where necessary

### 📉 Data Visualization
- Histograms
- Boxplots
- Bar charts
- Scatter plots
- Correlation heatmaps
- Distribution plots

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3.x |
| **Notebook Environment** | Jupyter Notebook |
| **Data Handling** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Dataset Source** | Kaggle |

---

## 🏗 Analysis Workflow

```text
Raw BigBasket Dataset
        ↓
Data Loading & Inspection
        ↓
Missing Value Analysis
        ↓
Data Cleaning & Preprocessing
        ↓
Univariate Analysis
        ↓
Bivariate Analysis
        ↓
Outlier Detection
        ↓
Visualization & Insights
        ↓
Interpretation of Results
```

---

## 📊 Visual Insights

### 1) Top-selling products
A few repeated products account for a large share of the top-selling items.

![Top 10 best-selling products](assets/top_products.png)

### 2) Sale price distribution
Most products are in the lower price range, with a long right tail for expensive items.

![Sale price distribution](assets/sale_price_distribution.png)

### 3) Sale price outliers
The boxplot shows many high-value outliers in the `sale_price` column.

![Sale price outliers](assets/sale_price_outlier.png)

### 4) Ratings distribution
Most ratings fall between 3.7 and 4.5, indicating generally positive product feedback.

![Ratings distribution](assets/ratings_distribution.png)

### 5) Price vs rating
There is almost no relationship between product price and rating.

![Price vs rating](assets/price_vs_rating.png)

### 6) Category-wise average sale price
Baby Care has the highest average sale price among the categories examined.

![Category average prices](assets/category_average_prices.png)

### 7) Brand-wise market price comparison
Cello shows the highest average market price among the top brands compared.

![Brand market prices](assets/brand_market_prices.png)

---

## 🔑 Key Findings

- The dataset is dominated by lower-priced products.
- Sale price is strongly right-skewed.
- **1,447** sale price outliers were identified using the IQR method.
- The outlier group had a mean sale price of **1208.51** and a median of **940.0**.
- After removing outliers, the cleaned dataset contained **17,393 rows**.
- Product ratings are generally high, with most values between **3.7 and 4.5**.
- Rating and sale price have almost no correlation (**-0.08**).
- **Baby Care** has the highest average sale price among the categories examined.
- **Cello** has the highest average market price among the top 5 brands studied.

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/bigbasket-product-analysis.git
cd bigbasket-product-analysis
```

### 2️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4️⃣ Open the Notebook

Open:

```text
Data Analysis.ipynb
```

Run all cells to reproduce the analysis.

---

## ⚠️ Limitations

- The analysis is based on a single dataset snapshot.
- Customer purchase behavior is not included.
- Insights are descriptive rather than predictive.
- Product availability and pricing may change over time.

---

## 🔮 Future Improvements

- Build a product price prediction model
- Create an interactive dashboard with Tableau or Power BI
- Perform deeper category-wise and brand-wise comparisons
- Add hypothesis testing for stronger statistical conclusions
- Extend the project with customer or sales data if available

---

## 👩‍💻 Author

**Ria Chadha**

---

<div align="center">

*Turning raw retail data into useful insights 📊*

</div>
