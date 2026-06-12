# 📈 Sales Prediction Pipeline using Machine Learning

![Project Banner](file:///d:/Sales-Prediction-Pipeline/badge.png)

A complete Python-based machine learning pipeline that predicts product sales based on advertising budgets allocated to TV, Radio, and Newspaper media platforms.

---

## 🔍 Overview & Objectives

In modern business, optimizing advertising spend across multiple channels is critical. This project focuses on analyzing how advertising investments on different media platforms influence overall product sales, and builds a robust **Linear Regression** model to predict future sales performance.

### Key Objectives:
* Analyze the correlation between advertising channels (TV, Radio, Newspaper) and product sales.
* Perform Exploratory Data Analysis (EDA) to find key business insights.
* Build, evaluate, and train a supervised Machine Learning regression model.

---

## 🛠️ Technologies & Libraries Used

* **Language:** Python
* **Data Processing:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn

---

## 📂 Project Structure

```text
Sales-Prediction-Pipeline/
├── Advertising.csv          # Dataset containing advertising budgets & sales
├── badge.png                # Project visualization / badge banner
├── README.md                # Documentation (this file)
├── Requirements.txt         # Project dependencies
└── sales_prediction.ipynb   # Jupyter Notebook containing analysis & modeling
```

---

## 🚀 Installation & Running

Follow these steps to set up the project locally:

### 1. Navigate to the Project Directory
```bash
cd Sales-Prediction-Pipeline
```

### 2. Install Dependencies
Make sure you have Python installed, then install the required libraries:
```bash
pip install -r Requirements.txt
```

### 3. Run the Jupyter Notebook
Start Jupyter Notebook or JupyterLab to run the analysis:
```bash
jupyter notebook sales_prediction.ipynb
```

---

## 📊 Exploratory Data Analysis (EDA) Insights

From the correlation analysis of features against the target variable `Sales`:

| Advertising Media | Correlation with Sales | Influence Level |
| :--- | :---: | :---: |
| **TV** | `0.78` | **High** (Strongest relationship) |
| **Radio** | `0.58` | **Moderate** |
| **Newspaper** | `0.23` | **Low** |

### Key Observations:
* **TV advertising** is the most crucial channel, exhibiting the highest correlation with sales.
* **Radio advertising** has a moderate positive impact and acts as a strong secondary channel.
* **Newspaper advertising** shows a very weak relationship with sales, suggesting that budgets might be optimized by shifting spend to TV or Radio.
* Independent features are not highly collinear, which is beneficial for the linear regression model.

---

## 🤖 Model Evaluation & Results

The dataset was split into **80% training** and **20% testing** sets. A **Linear Regression** model was trained and evaluated using standard regression metrics.

### Performance Metrics:

| Metric | Description | Value |
| :--- | :--- | :---: |
| **Mean Absolute Error (MAE)** | Average of absolute errors between actual and predicted sales | **1.46** |
| **Mean Squared Error (MSE)** | Average of squared errors between actual and predicted sales | **3.17** |
| **R² Score (Coefficient of Determination)** | Proportion of variance in sales explained by the features | **0.90 (90%)** |

> [!TIP]
> An **R² Score of 0.90** indicates that approximately **90% of the variance** in product sales is successfully explained and predicted by the advertising budgets on TV, Radio, and Newspaper combined.

---

## 👤 Author

* **Nandana Vinothkumar**
