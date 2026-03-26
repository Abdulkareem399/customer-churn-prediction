#  Customer Churn Prediction | Kaggle Playground Series

This repository presents a high-performance machine learning pipeline to predict customer churn using advanced feature engineering and CatBoost. The model achieves an impressive **Out-of-Fold (OOF) AUC score of 0.91626**, demonstrating strong predictive capability.

---

##  Project Overview

Customer churn prediction is a critical problem for subscription-based businesses. Accurately identifying customers likely to leave enables proactive retention strategies.

This project focuses on:
- Data preprocessing and cleaning
- Feature engineering for behavioral insights
- Robust model training with cross-validation
- Performance evaluation using AUC

---

##  Tech Stack

- **Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **Model:** CatBoost Classifier  
- **Validation:** Stratified K-Fold Cross Validation  

---

##  Pipeline Architecture

### 1️ Data Preprocessing & Feature Engineering

- Converted `TotalCharges` to numeric and handled missing values  
- Created **Charge Ratio** feature:
- - Engineered **Total Services** feature to count active services  
- Created **New Customer Flag**:
- 
---

### 2️ Model Configuration

- **Algorithm:** CatBoostClassifier  
- **Learning Rate:** 0.03  
- **Depth:** 6  
- **Iterations:** 2000  
- **Loss Function:** Logloss  
- **Evaluation Metric:** AUC  

---

### 3️ Training Strategy

- **Stratified K-Fold (5 splits)** to preserve class distribution  
- **Early Stopping (100 rounds)** to prevent overfitting  
- **Out-of-Fold Predictions** for reliable evaluation  

---

##  Model Performance

| Fold | AUC Score |
|------|----------|
| Fold 1 | 0.91591 |
| Fold 2 | 0.91708 |
| Fold 3 | 0.91625 |
| Fold 4 | 0.91740 |
| Fold 5 | 0.91472 |

### ✅ Overall OOF AUC: **0.91626**
