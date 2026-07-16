# Loan Approval Prediction using Machine Learning

## Project Overview

This project develops and compares several machine learning models to predict whether a loan application will be approved based on applicants' personal, financial, and credit-related information.

The project includes exploratory data analysis (EDA), data preprocessing, feature engineering, model development, evaluation, and comparison of multiple classification algorithms.

---

## Project Structure

```text
loan_analysis_simple/
│
├── data/
│   ├── loans_cleaned.csv
│   └── loans_modified.csv
│
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_modeling.ipynb
│   └── 05_hyperparameter_tuning.ipynb
│
├── outputs/
│   ├── models/
│   ├── plots/
│   └── results/
│
├── README.md
└── requirements.txt
```

---

## Dataset

The dataset contains demographic, financial, and credit-related information about loan applicants.

Target variable:

- **loan_status**
  - 1 = Approved
  - 0 = Rejected

Features include:

- Gender
- Marital status
- Number of dependents
- Education
- Self-employment
- Applicant income
- Co-applicant income
- Loan amount
- Loan amount term
- Credit history
- Property area

---

## Data Overview

The dataset was inspected to understand its structure, data types, missing values, and target variable distribution. This step provides the foundation for subsequent data cleaning and modeling.

---

## Data Cleaning

The data cleaning process includes:

- Removing the identifier column (`loan_id`)
- Handling missing values
- Checking for duplicates
- Correcting data types where necessary
- Saving the cleaned dataset for further analysis

---

## Exploratory Data Analysis (EDA)

The exploratory data analysis includes:

- Distribution of the target variable
- Missing value analysis
- Distribution of numerical variables
- Boxplots for outlier detection
- Relationships between categorical features and loan approval
- Correlation analysis of numerical variables

### Main Findings

- Credit history has the strongest relationship with loan approval.
- Applicant income and loan amount show a moderate positive correlation.
- Most numerical variables are right-skewed and contain outliers.
- Semiurban applicants have the highest loan approval rate.
- Married and graduate applicants are approved more frequently than other groups.

---

## Data Preprocessing

Before training the models, the following preprocessing steps were performed:

- Train-test split (80% training, 20% testing)
- Stratified sampling to preserve the class distribution
- Median imputation for numerical variables
- Most frequent imputation for categorical variables
- One-Hot Encoding of categorical features
- Standardization of numerical variables for Logistic Regression and Support Vector Machine

---

## Machine Learning

Five classification models were trained and compared:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- XGBoost
- Gradient Boosting

The models were evaluated using:

- Accuracy
- Precision
- Recall
- Weighted F1-score
- Classification Report
- Confusion Matrix

The weighted F1-score was used as the primary metric for selecting the best model.

---

## Results

XGBoost achieved the best overall performance with:

- Test Accuracy: **80.39%**
- Weighted F1-score: **0.7993**

Feature importance analysis identified **credit history** as the most influential predictor, followed by applicant income, loan amount, and co-applicant income.

Other relevant features include:

- Applicant income
- Loan amount
- Co-applicant income
- Marital status
- Property area

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

## Future Improvements

Possible extensions include:

- Hyperparameter optimization
- Cross-validation
- Feature selection
- Model explainability using SHAP
- Predicting loan approval without the `credit_history` feature

---

## Author

Anastasia Leiker

Data Science & Machine Learning Project