# 🧠 Stroke Prediction using Machine Learning

## 📌 Overview

This project predicts the likelihood of a stroke using patient health data and machine learning models.

## 📊 Dataset

* Healthcare Stroke Dataset
* Features:

  * Age
  * Hypertension
  * Heart Disease
  * BMI
  * Smoking Status

## ⚙️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

## 🚀 Workflow

1. Data Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Model Training
5. Model Evaluation

📊 Results & Output
Models Performances:

====================================================
  Logistic Regression
====================================================
  Accuracy : 74.66%
              precision    recall  f1-score   support

   No Stroke       0.99      0.74      0.85       972
      Stroke       0.14      0.80      0.24        50

    accuracy                           0.75      1022
   macro avg       0.56      0.77      0.54      1022
weighted avg       0.94      0.75      0.82      1022


====================================================
  Random Forest
====================================================
  Accuracy : 95.01%
              precision    recall  f1-score   support

   No Stroke       0.95      1.00      0.97       972
      Stroke       0.00      0.00      0.00        50

    accuracy                           0.95      1022
   macro avg       0.48      0.50      0.49      1022
weighted avg       0.90      0.95      0.93      1022


🔍 Confusion Matrix
![Confusion Matrices](images/confusion-matrices.png)
![Feature Importances](images/feature-importance.png)

🧠 Key Insights
Age is the most significant factor in stroke prediction
Patients with hypertension have higher risk
Smoking status also impacts predictions

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

## 👤 Author

Piyush
