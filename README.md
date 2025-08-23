# Fraud Detection System

This project is a fraud detection system developed in Python, leveraging a blend of machine learning models and graph-based feature engineering to enhance detection accuracy while handling imbalanced data via SMOTE.

## Overview

- Used models: XGBoost, Support Vector Machine (SVM), and Isolation Forest  
- Addressed data imbalance using **SMOTE** (Synthetic Minority Oversampling Technique)  
- Engineered graph-based features including **PageRank**, **in/out-degree**, and **transaction frequency** to boost detection performance  
- Achieved **89% precision** and **86% recall**, effectively reducing false positives  

## Dataset

This system uses the **Synthetic Transaction Monitoring Dataset (SAML-D)** from Kaggle. SAML-D is a tabular dataset designed for anti-money laundering research, featuring both normal and suspicious transactions along with a variety of attributes for experimentation.

Download dataset here:  
[https://www.kaggle.com/datasets/berkanoztas/synthetic-transaction-monitoring-dataset-aml](https://www.kaggle.com/datasets/berkanoztas/synthetic-transaction-monitoring-dataset-aml)

## Technologies Used

- Python  
- scikit-learn  
- XGBoost  
- imbalanced-learn (SMOTE)  

---

Built to explore real-world fraud detection using both traditional ML techniques and graph-based insights.
