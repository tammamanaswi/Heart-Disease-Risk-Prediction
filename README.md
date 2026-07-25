# Heart Disease Risk Prediction Using Machine Learning

## Project Overview

This project predicts the 10-year risk of Coronary Heart Disease (CHD) using the Framingham Heart Disease Dataset.

The project compares different data preprocessing techniques, feature selection methods, and machine learning models to identify the most effective approach for heart disease prediction.

---

## Problem Statement

Heart disease is one of the leading causes of death worldwide.

The goal of this project is to build a machine learning model that can predict whether a patient is likely to develop heart disease within the next 10 years based on demographic, lifestyle, and clinical factors.

---

## Dataset

**Dataset:** Framingham Heart Disease Dataset

- Total Records: 4,238
- Features: 16
- Target Variable: TenYearCHD

### Features Include

- Age
- Gender
- Education
- Smoking Status
- Cigarettes Per Day
- Blood Pressure Medication
- Stroke History
- Hypertension
- Diabetes
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- BMI
- Heart Rate
- Glucose

### Target Variable

- 0 → No Heart Disease
- 1 → Heart Disease within 10 Years

---

## Project Workflow

1. Data Loading
2. Missing Value Handling
3. Outlier Detection and Removal
4. Exploratory Data Analysis (EDA)
5. Feature Selection using RFE
6. Feature Scaling using StandardScaler
7. Class Balancing using SMOTE
8. Model Training
9. Hyperparameter Tuning
10. Model Evaluation
11. SHAP Explainability

---

## Data Preprocessing

### Missing Value Handling

- Education → Mode Imputation
- BPMeds → Mode Imputation
- cigsPerDay → Median Imputation
- BMI → Median Imputation
- heartRate → Median Imputation
- glucose → Median Imputation
- totChol → Median Imputation

### Alternative Approach

- KNN Imputation (n_neighbors=5)

---

## Feature Engineering

### Feature Selection

Recursive Feature Elimination (RFE) was used to identify the most important features.

### Class Balancing

SMOTE (Synthetic Minority Oversampling Technique) was applied to balance the target classes.

---

## Machine Learning Models

### Logistic Regression

- L1 Regularization
- Solver: liblinear
- C = 5

### Random Forest

Hyperparameter tuning using RandomizedSearchCV

### Gradient Boosting

Hyperparameter tuning using RandomizedSearchCV

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

---

## Results

| Model | ROC-AUC |
|---------|---------|
| Logistic Regression | 0.707 |
| Random Forest | 0.663 |
| Gradient Boosting | 0.639 |

### Best Model

Logistic Regression achieved the highest ROC-AUC score and was selected as the final model.

---

## Feature Importance

The most influential features were:

- Age
- Education
- Systolic Blood Pressure
- Heart Rate
- Diastolic Blood Pressure

SHAP analysis confirmed that age and blood pressure are major contributors to heart disease risk.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- SHAP

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-github-username>/Heart-Disease-Risk-Prediction.git
```

Move into the project directory:

```bash
cd Heart-Disease-Risk-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Project Structure

```text
Heart-Disease-Risk-Prediction/
│
├── data/
├── notebooks/
│   └── Heart_Disease_Prediction.ipynb
│
├── presentation/
│   └── Heart-Disease-Risk-Prediction.pptx
│
├── images/
│   ├── heatmap.png
│   ├── roc_curve.png
│   ├── feature_importance.png
│   └── shap_summary.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Author

Mounika Tamma

LinkedIn:
https://www.linkedin.com/in/tamma-mounika-4397bb286

GitHub:
https://github.com/tammamanaswi

---

## Conclusion

This project demonstrates how machine learning can be used to predict heart disease risk.

Among all the models tested, Logistic Regression achieved the best balance of performance, simplicity, and interpretability, making it the recommended model for this problem.
