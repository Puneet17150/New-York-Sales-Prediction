# New York Sales Prediction System

A comprehensive machine learning project focused on regression analysis and sales forecasting within the New York market. This project demonstrates the full data science lifecycle, from handling large-scale datasets to fine-tuning gradient-boosted models.

## 📊 Project Overview
This repository implements various machine learning algorithms to predict fare/sales amounts. The project emphasizes model comparison and feature importance, specifically handling high-dimensional data efficiently.

## 🛠️ Key Features
* **Model Benchmarking:** Comparison of **XGBoost**, **Random Forest**, **KNN**, and **Linear Regressions** (Lasso/Ridge).
* **Efficient Data Loading:** Utilized **Parquet** format for handling large-scale training data.
* **Submission Optimization:** Tracked and archived top-performing model results in the `best_submissions` directory.

## 🧰 Tech Stack
* **Language:** Python
* **ML Libraries:** Scikit-Learn, XGBoost, NumPy
* **Data Handling:** Pandas, PyArrow (for Parquet support)
* **Environment:** Anaconda / Jupyter Notebook

## 📁 Project Structure
```text
├── best_submissions/   # Top-performing CSV outputs
├── final project.ipynb # Main analysis, EDA, and model training
├── requirement.txt     # Python dependencies
└── README.md           # Project documentation
