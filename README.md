# Telecom Customer Churn Prediction

## Project Overview
This project focuses on predicting customer churn in the telecommunications industry using Machine Learning.

The goal is to identify customers who are likely to leave the service by analyzing their usage patterns, subscription details, customer information, and service-related features.

## Problem Statement
Customer churn is an important challenge for telecommunication companies. Predicting which customers are more likely to leave can help businesses understand customer behavior and take proactive steps to improve retention.

This project approaches churn prediction as a **Binary Classification Problem**.

## Dataset
The dataset contains customer-related information, including:

- Revenue and usage features
- Call-related features
- Subscription information
- Service-related features
- Device information
- Customer demographics

The target variable is `churn`:
- `0`: Customer did not churn.
- `1`: Customer churned.

## Project Workflow

### 1. Data Understanding & Exploratory Data Analysis (EDA)
- Understanding the dataset structure and features.
- Analyzing the target distribution.
- Investigating missing values.
- Exploring feature distributions and relationships with churn.
- Identifying patterns that may help explain customer behavior.

### 2. Data Preprocessing
- Handling missing values.
- Separating numerical and categorical features.
- Applying appropriate transformations.
- Using Scikit-learn Pipelines and ColumnTransformer to organize preprocessing.

### 3. Feature Engineering & Selection
- Creating additional features to capture useful patterns.
- Grouping features based on their business meaning.
- Comparing different feature combinations.
- Analyzing feature importance to understand their contribution to prediction.

### 4. Model Development
Different Machine Learning models were explored and compared, including:

- Logistic Regression
- XGBoost Classifier

### 5. Model Evaluation
Stratified 5-Fold Cross-Validation was used to evaluate model performance.

The evaluation metrics include:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

ROC-AUC was used as the main metric for comparing models.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Repository Structure

```text
Telecom-Churn-Prediction/
│
├── README.md
├── requirements.txt
└── Telecom_Churn_Prediction.ipynb
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com
```

2. Install the required libraries:

```bash
pip install -r requirements_telecom.txt
```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Make sure the dataset is available and update its file path if necessary.

5. Run the notebook cells in order.

## Project Goal
The main goal of this project is to follow a structured Machine Learning workflow, from understanding the data and exploring customer behavior to feature engineering, model development, and performance evaluation.

---

**Note:** This is an initial practice project developed to gain hands-on experience with Machine Learning. The model performance is not optimal and can be improved further.
