# Customer Churn Prediction Using Machine Learning

## Project Overview

This project focuses on analysing e-commerce customer behaviour and predicting whether a customer is likely to leave (Churn) or continue using the platform (Retained).

The project uses Exploratory Data Analysis (EDA) and Machine Learning classification algorithms to identify customer churn patterns and predict potential customer churn.

## Objectives

- Analyse customer behaviour and purchasing patterns.
- Identify factors associated with customer churn.
- Perform data cleaning and feature engineering.
- Visualise important customer trends using EDA.
- Train and compare Machine Learning classification models.
- Predict churn probability for individual customers.

## Dataset Information

  Dataset: E-Commerce Customer Churn Dataset (5,630 records). Download the original dataset from its source and place E Commerce Dataset.xlsx in the project root before running the notebook.
- **Dataset:** E Commerce Dataset
- **Total Records:** 5,630 customers
- **Original Columns:** 20
- **Input Features After Feature Engineering:** 23
- **Target Variable:** Churn

### Target Variable

| Value | Meaning |
|---|---|
| 0 | Customer Retained |
| 1 | Customer Churned |

### Customer Distribution

- Retained Customers: 83.16%
- Churned Customers: 16.84%

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

1. **Data Loading:** Importing the e-commerce dataset.
2. **Data Cleaning:** Handling missing values and correcting inconsistent categorical values.
3. **Feature Engineering:** Creating five additional customer behaviour parameters.
4. **Exploratory Data Analysis:** Analysing churn distribution, tenure, satisfaction, complaints and correlations.
5. **Data Preprocessing:** Encoding categorical variables and splitting the dataset.
6. **Model Training:** Training Logistic Regression and Random Forest.
7. **Model Evaluation:** Comparing accuracy, precision, recall, F1-score and confusion matrices.
8. **Customer Prediction:** Predicting churn probability for individual customer profiles.

## Feature Engineering

Five additional features were created:

| Feature | Description |
|---|---|
| TenurePerDevice | Tenure relative to registered devices |
| CashbackPerOrder | Cashback relative to order count |
| ComplaintRiskScore | Combines complaint status and tenure |
| AppEngagementRatio | Relates app usage to days since last order |
| CouponUsageRate | Coupon usage relative to order count |

## Exploratory Data Analysis

The project includes the following visualisations:

1. Customer Retention vs Churn Distribution
2. Customer Tenure Density (KDE Plot)
3. Customer Satisfaction and Complaint Analysis
4. Top 10 Parameters Associated with Churn

## Machine Learning Models

Two classification models were implemented:

### 1. Logistic Regression
Used as the baseline classification model.

### 2. Class-Weighted Random Forest
Used to identify complex customer behaviour patterns and predict churn probability.

A prediction threshold of 0.55 was used for the Random Forest model.

## Model Performance Comparison

The following results were obtained during model evaluation:

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 81.2% | 96.9% |
| Precision | 46.8% | 98.1% |
| Recall | 84.2% | 83.2% |
| F1-Score | 60.1% | 90.0% |

*Note: These are experimental results from the current train-test evaluation. Further validation is required before interpreting them as expected real-world performance.*

## Model Evaluation

The models were evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1-Score
- Confusion Matrix

## Individual Customer Prediction

A custom Python function was developed to:

- Accept individual customer information.
- Automatically calculate the five engineered features.
- Encode categorical information.
- Generate churn probability using the trained Random Forest model.
- Classify customers using the 0.55 prediction threshold.

Two sample customer profiles were tested:
- A new customer who filed a complaint.
- A long-term customer who did not file a complaint.

## How to Run the Project

### Prerequisites

- Python 3.10 or later
- VS Code
- Jupyter Notebook extension

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

Open the cloned folder in VS Code.

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Add the Dataset

Place `E Commerce Dataset.xlsx` in the same folder as `EDA2.ipynb`.

The dataset must contain the `E Comm` worksheet.

### Step 5: Open the Notebook

Open `EDA2.ipynb` in VS Code.

Select your Python kernel.

### Step 6: Execute the Notebook

Select **Restart Kernel → Run All** to execute all cells in the correct order.

## Project Structure

```text
Customer-Churn-Prediction/
│
├── EDA2.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── screenshots/
    ├── churn_distribution.png
    ├── tenure_analysis.png
    ├── correlation_analysis.png
    ├── model_comparison.png
    └── confusion_matrices.png
```

## Conclusion

This project demonstrates how Exploratory Data Analysis and Machine Learning can be used to understand customer behaviour and predict potential customer churn.

By comparing Logistic Regression and Random Forest, the project evaluates different classification approaches and demonstrates how customer churn predictions can support customer retention strategies.