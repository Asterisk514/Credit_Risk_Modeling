# Loan Approval Prediction

This project focuses on building a machine learning model to predict loan approval status. It involves a complete data science pipeline, from data ingestion and cleaning to model building and evaluation.

---

## 1. Project Objective
The goal is to develop a robust predictive model that classifies loan applicants into four risk categories (**P1**, **P2**, **P3**, **P4**) to assist financial institutions in their credit decisions.

---

## 2. Key Steps and Methodology

### Data Sourcing and Integration
- Loaded and merged two datasets (`case_study1.xlsx` and `case_study2.xlsx`) using the common `PROSPECTID` key.

### Data Preprocessing
- Handled missing values represented by `-99999`:
  - Dropped columns and rows based on a defined missing value threshold.
- Converted the **EDUCATION** feature into a numerical ordinal scale to preserve order.
- Applied **one-hot encoding** to categorical variables (`MARITALSTATUS`, `GENDER`, etc.).

### Feature Selection
- Used **Chi-Square** tests for categorical features and **ANOVA** for numerical features to assess statistical significance with the target variable.
- Calculated **Variance Inflation Factor (VIF)** to detect and remove features with high multicollinearity, improving model stability.

### Model Development
- Split the dataset into **training** and **testing** sets.
- Trained and evaluated three classification models:
  1. **Random Forest Classifier**
  2. **XGBoost Classifier**
  3. **Decision Tree Classifier**

---

## 3. Technologies and Libraries
- **pandas** – Data manipulation and analysis
- **numpy** – Numerical operations
- **scikit-learn (sklearn)** – Data splitting, model training, and evaluation
- **xgboost** – Gradient-boosting framework
- **scipy** & **statsmodels** – Statistical analysis and feature selection

---

## 4. How to Run
1. Ensure you have the following files in your working directory:
   - `case_study1.xlsx`
   - `case_study2.xlsx`
2. Install the required libraries:
   ```bash
   pip install pandas numpy scikit-learn xgboost scipy statsmodels
