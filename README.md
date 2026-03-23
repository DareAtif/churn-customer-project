# Customer Churn Prediction

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.2%2B-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-1.7%2B-red.svg)](https://xgboost.readthedocs.io/)

A comprehensive machine learning project for predicting customer churn in the banking sector. This repository contains complete exploratory data analysis (EDA), feature engineering, and multiple predictive models to identify customers at risk of leaving.

## 📊 Project Overview

This project analyzes bank customer data to predict churn (customers who leave the bank). The dataset contains 10,000 customer records with various features including demographics, account information, and banking behavior.

### Key Objectives:
- Perform comprehensive exploratory data analysis to understand churn patterns
- Engineer meaningful features to improve model performance
- Build and compare multiple machine learning models
- Identify the most important factors driving customer churn
- Provide actionable business insights and recommendations

### Dataset Features:
- **Demographics**: Age, Gender, Geography, Credit Score
- **Account Information**: Balance, Tenure, Number of Products
- **Banking Behavior**: Active Member status, Credit Card ownership
- **Financial**: Estimated Salary
- **Target**: Exited (1 = Churned, 0 = Retained)

## 📈 Results Summary

| Model | ROC-AUC | F1-Score | Recall | Precision |
|-------|---------|----------|--------|-----------|
| **Stacking Classifier** | **0.872** | **0.673** | 0.682 | 0.664 |
| XGBoost (Tuned) | 0.870 | 0.668 | 0.674 | 0.663 |
| LightGBM (Tuned) | 0.869 | 0.665 | 0.671 | 0.660 |
| CatBoost | 0.866 | 0.660 | 0.668 | 0.653 |
| Random Forest | 0.857 | 0.644 | 0.641 | 0.648 |

### Key Findings:
- **Highest risk segments**: Germany-based customers, inactive members, customers with 3+ products
- **Most important features**: Age, Balance, Active Member status, Geography, Number of Products
- **Germany** has the highest churn rate (32.4%) compared to France (16.2%) and Spain (16.7%)
- **Inactive members** are 2x more likely to churn than active members
- **Females** churn at a higher rate (25.1%) than males (16.4%)

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager

