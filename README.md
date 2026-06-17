# CodeAlpha Internship - Sales Prediction using Python

This repository contains the complete source code and documentation for **Task 4: Sales Prediction**, completed during my Data Science Internship at **CodeAlpha**.

## 📌 Project Overview
The objective of this project is to forecast future product sales based on advertising expenditures across three main channels: TV, Radio, and Newspaper. Analyzing marketing spend impacts helps businesses optimize their advertising budgets to maximize sales revenue.

## 📊 Dataset Features
The dataset consists of historical media advertising budgets and sales volumes:
* `TV`: Advertising dollars spent on TV commercials.
* `Radio`: Advertising dollars spent on Radio slots.
* `Newspaper`: Advertising dollars spent on Newspaper prints.
* **`Sales` (Target Variable)**: Net sales units of the product.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Libraries Used:** * `Pandas` & `NumPy` (Data Engineering)
  * `Matplotlib` & `Seaborn` (Visualizations)
  * `Scikit-Learn` (Linear Regression Modeling)

## 🚀 Machine Learning Steps
1. **Data Cleaning:** Cleared the arbitrary indexing columns and verified that no missing records existed.
2. **Feature Allocation:** Divided data into channel predictors and targeted sales outputs.
3. **Data Splitting:** Applied an 80/20 train-test split for unbiased evaluation metrics.
4. **Model Execution:** Trained a multi-variable **Linear Regression** model to quantify the unique weights of each advertisement medium.
5. **Evaluation:** Measured performance using Mean Absolute Error (MAE) and the $R^2$ score.

