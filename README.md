📌 Logistic Regression – Binary Classification Project

📄 Project Overview

This project demonstrates the step-by-step implementation of Logistic Regression for a binary classification problem using the Breast Cancer dataset from sklearn.datasets.
The model predicts whether a tumor is malignant or benign based on medical measurements.


---

🛠 Steps Followed

1. Dataset Selection

Used Breast Cancer dataset from scikit-learn

Target variable: 0 (malignant), 1 (benign)



2. Train/Test Split & Feature Standardization

Used train_test_split() for 80-20 split

Applied StandardScaler to normalize features



3. Model Training

Fitted Logistic Regression model using sklearn.linear_model.LogisticRegression



4. Model Evaluation

Metrics used:

Confusion Matrix

Precision

Recall

ROC-AUC Score


Generated classification report for detailed performance analysis



5. Threshold Tuning

Changed default threshold (0.5) to improve recall or precision based on project needs

Recalculated metrics with custom threshold



6. Sigmoid Function Explanation

Mathematical formula:




\sigma(z) = \frac{1}{1 + e^{-z}}
