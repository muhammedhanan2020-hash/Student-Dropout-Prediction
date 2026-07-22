# 1. Introduction

Student dropout is one of the major challenges faced by higher educational institutions worldwide. Students may discontinue their education due to various academic, financial, personal, and social factors. A high dropout rate not only affects the future of students but also impacts the academic performance, reputation, and overall success of educational institutions. Therefore, identifying students who are at risk of dropping out at an early stage has become an important task for universities.

Early dropout prediction enables educational institutions to provide timely support to students before they decide to discontinue their studies. Appropriate interventions such as academic mentoring, financial assistance, counseling, and student support programs can improve student retention and increase graduation rates. However, predicting student dropout is a challenging task because it is influenced by multiple factors rather than a single reason.

Machine learning provides an effective solution to this problem by learning patterns from historical student data and using those patterns to predict the likelihood of dropout for newly admitted students. Unlike traditional statistical approaches, machine learning models can identify complex relationships among demographic, academic, and financial factors, making them suitable for educational prediction tasks.

In addition to making accurate predictions, it is equally important to understand the reasons behind those predictions. An explainable machine learning framework provides transparency by identifying the factors that contribute most to a student's predicted risk level. This helps educational institutions build trust in the predictive system and supports informed decision-making.

The primary objective of this project is to develop an explainable machine learning framework for early student dropout prediction using only the information available at the time of admission. By focusing on admission-time prediction, the proposed system aims to identify students who may be at risk before academic performance data from later semesters become available. This enables educational institutions to implement early intervention strategies that improve student retention and academic success.

# 2. Problem Statement

Most existing approaches identify students who are at risk of dropping out only after one or more semesters of academic performance are available. At that stage, opportunities for early intervention may already have been missed.

This project addresses the problem by developing an admission-time prediction model. The model uses demographic, academic, and financial information collected during student admission to estimate the probability of dropout before the student begins their academic journey. The primary objective is to support universities in implementing early intervention strategies for students identified as being at high risk.

# 3. Dataset Description

The dataset used in this project contains historical records of university students along with demographic, academic, financial, and socioeconomic information. The target variable classifies each student into one of three categories: **Graduate**, **Dropout**, or **Enrolled**.

The dataset contains information such as age at enrollment, admission grade, previous qualification grade, marital status, course, scholarship status, debtor status, tuition fee status, parental education, parental occupation, and several academic performance indicators.

For this project, only the features available at the time of admission were selected for model development. Variables representing first-semester and second-semester academic performance were excluded to avoid data leakage and to ensure that the prediction model reflects a realistic admission-time decision-making scenario.

# 4. Data Understanding

The dataset was imported into Python using the Pandas library within a Visual Studio Code Jupyter Notebook environment. Initial exploration was performed using functions such as `head()`, `shape`, `info()`, `describe()`, `columns`, `dtypes`, and `isnull().sum()` to understand the structure and quality of the data.

The dataset was found to be well structured, with no missing values across the selected features. Data types were verified to ensure that numerical and categorical variables were correctly identified for subsequent analysis. The target variable consisted of three classes representing graduate, dropout, and enrolled students.

Understanding the structure of the dataset before analysis ensured that the subsequent exploratory data analysis and machine learning stages were based on reliable and consistent data.

# 5. Data Cleaning

Data quality assessment showed that the dataset required minimal preprocessing. No missing values were identified, and the dataset was free from major inconsistencies that could affect analysis.

The primary preprocessing task involved selecting only those features that would be available during student admission. Academic performance variables from the first and second semesters were excluded because they represent future information and could introduce data leakage into the predictive model.

This preprocessing step ensures that the developed machine learning model can be applied realistically to newly admitted students.

# 6. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the characteristics of the dataset and identify patterns associated with student dropout. The analysis involved examining the distribution of the target variable, exploring demographic, academic, and financial features, and studying the relationships between selected variables. Various statistical summaries and visualizations, including bar charts, pie charts, histograms, cross-tabulations, and correlation analysis, were used to gain insights that would support feature selection and the development of the machine learning model.

## 6.1 Target Variable Analysis

### Objective

The objective of this analysis is to examine the distribution of the target variable and determine whether the dataset is balanced. Understanding the class distribution is important because an imbalanced dataset can influence the performance and evaluation of machine learning models.

### Method

The distribution of the target variable was analyzed by calculating the percentage of students in each class using normalized value counts. A pie chart was used to visualize the proportion of students belonging to the Graduate, Dropout, and Enrolled categories.

### Observation

The analysis showed that approximately 49% of the students graduated, 32% dropped out, and 17% remained enrolled. The Graduate class represents the largest proportion of the dataset, while the Enrolled class contains the fewest records.

### Interpretation

The dataset shows a moderate class imbalance, with the Graduate category containing more samples than the other classes. Although all three classes are sufficiently represented, the imbalance should be considered during model evaluation to ensure that the predictive model performs well across all categories rather than favoring the majority class.

## 6.1 Target Variable Analysis

### Objective

The objective of this analysis is to examine the distribution of the target variable and determine whether the dataset is balanced. Understanding the class distribution is important because an imbalanced dataset can influence the performance and evaluation of machine learning models.

### Method

The distribution of the target variable was analyzed by calculating the percentage of students in each class using normalized value counts. A pie chart was used to visualize the proportion of students belonging to the Graduate, Dropout, and Enrolled categories.

### Observation

The analysis showed that approximately 49% of the students graduated, 32% dropped out, and 17% remained enrolled. The Graduate class represents the largest proportion of the dataset, while the Enrolled class contains the fewest records.

### Interpretation

The dataset shows a moderate class imbalance, with the Graduate category containing more samples than the other classes. Although all three classes are sufficiently represented, the imbalance should be considered during model evaluation to ensure that the predictive model performs well across all categories rather than favoring the majority class.

### Key Findings

Graduate students formed the largest class (≈49%), followed by Dropout (≈32%) and Enrolled (≈17%).
Female students showed a higher dropout proportion than male students in this dataset.
Debtor students had a substantially higher dropout rate than non-debtors.
Scholarship holders exhibited higher graduation rates than non-scholarship students.
Students aged 26–30 had the highest observed dropout rate among the analyzed age groups.
Previous qualification grade and admission grade showed a moderate positive correlation (r ≈ 0.58).
Debtor status and tuition-fee status showed a moderate negative correlation (r ≈ -0.41), indicating that students with outstanding debts were less likely to have their tuition fees up to date.


model A output

    Model	               Accuracy	    Dropout Recall	Graduate Recall	Enrolled Recall
Logistic Regression 	   62.3%	    55%	            85%	            11%

***logistic regression comparison with random forest
 
 "Multiple machine learning algorithms were evaluated to identify the most suitable model for early student dropout prediction. Logistic Regression achieved the highest accuracy among the evaluated baseline models using only early-available student information. Decision Tree and Random Forest were also assessed to compare predictive performance and understand the impact of non-linear models

### model comparison

Model	            Accuracy	Dropout Recall	Graduate Recall	Enrolled Recall
Logistic Regression	62.26%	    55%	            85%	            11%
Decision Tree	    54.01%	    52%	            64%	            30%
Random Forest	    57.97%	    57%	            73%	            18%
Tuned Random Forest	62.71%	    58%	            86%	            7%

### Feature Importance Analysis

Feature importance was extracted from the tuned Random Forest model to identify the variables that contributed most to the prediction of student outcomes. The analysis revealed that Tuition fees up to date was the most influential feature, followed by Age at enrollment, Admission grade, Previous qualification (grade), and Scholarship holder. These findings support the exploratory data analysis, where financial stability, academic background, and age were identified as important factors associated with student success and dropout.

The feature Debtor also contributed to the prediction, although its importance was lower than expected. Gender and several course- and marital-status-related features showed relatively low importance, indicating that they had a smaller influence on the model's predictions. Overall, the feature importance analysis demonstrates that financial and academic characteristics are the strongest predictors of early student dropout in this dataset.