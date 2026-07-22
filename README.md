# 🎓 Explainable Machine Learning Framework for Student Dropout Prediction

## 📖 Project Overview

Student dropout is a major challenge faced by educational institutions worldwide. Identifying students who are at risk of dropping out at an early stage enables institutions to provide timely academic, financial, and personal support.

This project develops an **Explainable Machine Learning Framework** that predicts whether a student is likely to **Dropout**, **Graduate**, or remain **Enrolled** using only information available during admission and early enrollment. The project emphasizes **early prediction** by avoiding data leakage from future academic performance.

---

## 🎯 Objectives

- Understand the student dataset through exploratory data analysis (EDA).
- Identify the major factors associated with student dropout.
- Build multiple machine learning models for comparison.
- Predict student outcomes using early-stage student information.
- Explain the model's predictions using feature importance.

---

## 📂 Dataset

**Dataset Name**

Student Dropout & Academic Success Prediction Dataset

The dataset contains student information including:

- Demographic information
- Academic background
- Financial information
- Admission details
- Student outcome (Target)

### Target Classes

- 🎓 Graduate
- 📚 Enrolled
- ❌ Dropout

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook (VS Code)

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Data quality assessment
- Missing value analysis
- Duplicate value analysis
- Univariate analysis
- Bivariate analysis
- Multivariate analysis
- Correlation analysis

### Key Findings

- Older students showed a higher dropout tendency.
- Students with scholarships had higher graduation rates.
- Financial instability (debtor status and tuition fee status) influenced student outcomes.
- Higher admission grades were generally associated with better graduation outcomes.
- Financial and academic factors were identified as the strongest predictors.

---

## ⚙️ Machine Learning Workflow

```
Dataset
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Feature Selection
      ↓
One-Hot Encoding
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Hyperparameter Tuning
      ↓
Feature Importance
```

---

## 🤖 Models Implemented

- Logistic Regression
- Decision Tree
- Random Forest
- Tuned Random Forest (Grid Search CV)

---

## 📈 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 62.26% |
| Decision Tree | 54.01% |
| Random Forest | 57.97% |
| ⭐ Tuned Random Forest | **62.71%** |

---

## 🔍 Feature Importance

The Random Forest model identified the following as the most important features:

- Tuition fees up to date
- Age at enrollment
- Admission grade
- Previous qualification grade
- Scholarship holder
- Debtor
- Gender

These findings support the observations made during Exploratory Data Analysis.

---

## 📁 Project Structure

```
Student-Dropout-Prediction
│
├── notebooks
│   ├── 01_Dataset_Understanding.ipynb
│   ├── 02_EDA.ipynb
│   └── 03_Model_Building.ipynb
│
├── data
│
├── report
│
├── images
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Future Improvements

- Improve prediction of the Enrolled class.
- Experiment with XGBoost and LightGBM.
- Perform advanced hyperparameter tuning.
- Deploy the model as a web application.
- Apply Explainable AI techniques such as SHAP and LIME.

---

## 👨‍💻 Author

**Muhammed Hanan**

AI & Data Science Student

---

## ⭐ Acknowledgement

This project was developed as part of my learning journey in Machine Learning and Data Science. It focuses on understanding the complete machine learning workflow, from data exploration to building explainable predictive models for early student dropout prediction.