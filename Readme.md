# 📊 Customer Churn Prediction

## 📌 Project Overview

This project focuses on predicting customer churn — identifying customers who are likely to leave a company’s services. Customer retention is a critical business challenge, as retaining existing customers is often more cost-effective than acquiring new ones.

The project involves **Exploratory Data Analysis (EDA)**, handling **class imbalance** (a common issue in churn datasets), and building multiple classification models. The aim is not only to achieve good accuracy but also to maximize the recall for churners, ensuring that more at-risk customers are correctly identified.

---

## 🔍 Dataset

* The dataset contains customer demographic information, subscription details, and billing history.
* Target variable: **Churn** (1 = churned, 0 = not churned).
* The dataset is imbalanced, with significantly more non-churners than churners.

---

## ⚙️ Steps Performed

### 1. Exploratory Data Analysis (EDA)

* **Churn Rate Distribution**: Examined imbalance between churners and non-churners.
* **Feature Insights**: Distribution of churn across gender, contract type, payment method, tenure, and monthly charges.
* **Correlation Analysis**: Heatmap of numeric features to identify relationships.

### 2. Handling Class Imbalance

* **SMOTE (Synthetic Minority Oversampling Technique):** Balanced the training set by generating synthetic churner samples. Improved recall for churners, though overall accuracy dropped slightly.
* **Class Weight Adjustment:** Penalized misclassification of churners within models. This provided a good balance between recall and precision.

### 3. Model Building

Implemented and evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* AdaBoost (with Random Forest base)

### 4. Evaluation Metrics

* **Confusion Matrix**
* **Accuracy, Precision, Recall, F1-score**
* **ROC-AUC**

Focus was on improving **recall for churners (Class 1)**, as identifying potential churners is more valuable than maximizing raw accuracy.

---

## 📈 Results & Insights

* Baseline models without balancing achieved high accuracy but failed to detect churners.
* **SMOTE** significantly improved recall for churners but slightly lowered overall accuracy.
* **Class weights** provided the best trade-off, improving minority class detection without synthetic data.
* Key factors influencing churn included **contract type, payment method, tenure, and monthly charges**.

---

## ✅ Conclusion

* Addressing **class imbalance** was crucial to build useful models.
* **Accuracy alone was misleading** — recall and F1-score were better indicators of real performance.
* The project shows how data preprocessing, feature understanding, and the right evaluation strategy can transform model results.
* From a business standpoint, detecting churners (even with modest accuracy) provides actionable insights for customer retention strategies.

---

## 📂 Repository Structure

```
├── data/               # Dataset 
├── notebooks/          # Jupyter notebooks with EDA, Model building and evaluation.
├── images/             # Plots (EDA, confusion matrix, ROC curves)
├── README.md           # Project documentation
```

---

## 🚀 Future Improvements

* Implement advanced models (XGBoost, LightGBM, CatBoost).
* Hyperparameter tuning for better performance.


⭐ Don’t forget to star this repository if you find it helpful!

---
