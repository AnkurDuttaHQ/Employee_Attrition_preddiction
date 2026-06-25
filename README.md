# 📊 Employee Attrition Prediction using Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-orange?style=for-the-badge&logo=pandas"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-f7931e?style=for-the-badge&logo=scikitlearn"/>
  <img src="https://img.shields.io/badge/CatBoost-Gradient%20Boosting-yellow?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>
</p>

---

# 📌 Project Overview

Employee attrition is one of the biggest challenges faced by organizations. Losing experienced employees leads to increased recruitment costs, additional training expenses, lower productivity, and loss of organizational knowledge.

The objective of this project is to build a Machine Learning model capable of predicting whether an employee is likely to leave the company based on demographic information, job-related factors, compensation, satisfaction levels, and work environment.

The project combines **Exploratory Data Analysis (EDA), Feature Engineering, Machine Learning, Hyperparameter Tuning, Class Imbalance Handling, and Business Insights** to provide actionable recommendations for HR teams.

---

# 🎯 Objectives

- Predict employee attrition using Machine Learning.
- Identify the major factors influencing employee turnover.
- Compare multiple classification models.
- Handle class imbalance effectively.
- Generate business recommendations for HR departments.
- Build an interpretable solution for decision making.

---

# 📂 Dataset

**Dataset Name**

IBM HR Analytics Employee Attrition & Performance

- Total Records: **1470**
- Features: **35 Original Features**
- Target Variable: **Attrition**

Target Classes

- 0 → Employee Stayed
- 1 → Employee Left

Dataset Source

https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- CatBoost
- Imbalanced-Learn (SMOTE)

---

# 🔍 Exploratory Data Analysis (EDA)

A detailed exploratory analysis was performed before model development.

### Data Cleaning

- Checked missing values
- Verified duplicate records
- Removed unnecessary columns
- Converted target variable into binary format
- Encoded categorical variables
- Standardized numerical features

---

# 📈 Exploratory Visualizations

The following visualizations were created:

- Attrition Distribution
- Correlation Heatmap
- Department-wise Attrition Rate
- Job Role-wise Attrition Rate
- Monthly Income vs Attrition
- Work-Life Balance Analysis
- Business Travel Analysis
- Marital Status Analysis
- Gender Analysis
- Overtime Analysis
- Numerical Feature Boxplots
- Feature Importance
- ROC Curve Comparison
- Confusion Matrix

---

# 📊 Key Business Insights

The exploratory analysis revealed several important patterns:

- Employees who are **Single** have a noticeably higher attrition rate than Married and Divorced employees.

- Employees who **frequently travel for business** are significantly more likely to leave.

- Employees working **Overtime** show the highest employee turnover.

- Sales Executives experience one of the highest attrition rates among all job roles.

- The Sales and Research & Development departments contribute the largest proportion of employee exits.

- Employees with lower Job Satisfaction and Environment Satisfaction are more likely to resign.

- Compensation influences retention, but salary alone does not explain employee turnover.

---

# ⚙️ Feature Engineering

The following preprocessing steps were performed:

### Removed Features

- EmployeeNumber
- Over18
- StandardHours

These columns contained either unique identifiers or constant values that do not contribute to prediction.

---

### Encoding

- Binary categorical variables → One-Hot Encoding
- Multi-category variables → Label Encoding

Final Dataset

- **45 Features**

---

### Feature Scaling

StandardScaler was applied before training Logistic Regression.

---

# ⚖️ Handling Class Imbalance

The dataset contains significantly fewer employees who left the company.

To address this issue:

- Applied **SMOTE (Synthetic Minority Over-sampling Technique)** on the training data.
- Generated synthetic samples for the minority class.
- Improved Recall and F1-Score considerably.

---

# 🤖 Machine Learning Models

The following models were trained and compared:

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier
- CatBoost Classifier (Additional Experiment)

---

# 🔧 Hyperparameter Tuning

To improve model performance, hyperparameters were optimized using:

- RandomizedSearchCV
- Cross Validation
- F1 Score as optimization metric

Models tuned:

- Logistic Regression
- Random Forest
- Gradient Boosting
- CatBoost

---

# 🎯 Threshold Optimization

Instead of using the default prediction threshold (0.50), the CatBoost model's threshold was optimized to **0.35**.

This significantly improved:

- Recall
- F1 Score

while maintaining strong overall accuracy.

---

# 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---------|---------|-----------|---------|----------|----------|
| Logistic Regression | 80.27% | 40.35% | 48.94% | 44.23% | 76.91% |
| Random Forest | 84.35% | 53.85% | 14.89% | 23.33% | 75.48% |
| Gradient Boosting | 84.35% | 52.63% | 21.28% | 30.30% | 76.91% |
| ⭐ CatBoost | **84.35%** | **50.94%** | **57.45%** | **54.00%** | **80.29%** |

---

# 🏆 Best Model

## CatBoost Classifier

The CatBoost model achieved the best balance between precision and recall after threshold optimization.

Final Performance

- Accuracy → **84.35%**
- Precision → **50.94%**
- Recall → **57.45%**
- F1 Score → **54.00%**
- ROC-AUC → **80.29%**

---

# ⭐ Top 10 Important Features

The CatBoost model identified the following features as the most influential in predicting employee attrition:

| Rank | Feature |
|------|---------|
| 1 | MaritalStatus_Single |
| 2 | Department_Research & Development |
| 3 | StockOptionLevel |
| 4 | MaritalStatus_Married |
| 5 | JobSatisfaction |
| 6 | EducationField_Life Sciences |
| 7 | BusinessTravel_Travel_Frequently |
| 8 | EnvironmentSatisfaction |
| 9 | Department_Sales |
| 10 | BusinessTravel_Travel_Rarely |

---

# 📈 Business Recommendations

Based on the analysis:

### Recommendation 1

Develop targeted retention programs for employees working in:

- Sales
- Research & Development

especially employees reporting lower job satisfaction.

---

### Recommendation 2

Reduce unnecessary business travel wherever possible and improve employee work-life balance through flexible policies and recognition programs.

---

# 📁 Project Structure

```
EmployeeAttritionPrediction/
│
├── analysis.ipynb
├── HR_Attrition.csv
├── summary.pdf
├── README.md
│
├── charts/
│   ├── attrition_distribution.png
│   ├── attrition_rate_department.png
│   ├── attrition_rate_jobrole.png
│   ├── monthly_income_vs_attrition.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrix_catboost.png
│   ├── top10_feature_importance.png
│   ├── roc_curve_comparison.png
│
└── requirements.txt
```

---

# 🚀 Future Improvements

Possible enhancements include:

- SHAP Explainability
- Employee Risk Dashboard using Streamlit
- XGBoost & LightGBM comparison
- Probability-based risk scoring
- HR Recommendation System
- Real-time employee attrition prediction API

---

# 📚 Learning Outcomes

This project helped strengthen my understanding of:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Feature Encoding
- Class Imbalance Handling
- SMOTE
- Model Selection
- Hyperparameter Tuning
- Threshold Optimization
- Feature Importance Analysis
- Business-Oriented Data Storytelling
- Machine Learning Model Evaluation

---

# 👨‍💻 Author

## Ankur Dutta

**AI Engineer | Full Stack Developer | Machine Learning Enthusiast**

GitHub: https://github.com/AnkurDuttaHQ

LinkedIn: https://linkedin.com/in/ankurdutta

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
