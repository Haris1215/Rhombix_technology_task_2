# Credit Scoring Model Using Machine Learning

## Project Overview

This project develops a Credit Scoring Model to predict the creditworthiness of loan applicants using machine learning techniques.

The model analyzes applicant information such as income, employment length, loan characteristics, and credit history to determine whether a loan application should be considered creditworthy.

The project demonstrates the complete machine learning workflow including preprocessing, exploratory data analysis, model development, and evaluation.

---

## Objective

Build a machine learning model that predicts loan status and supports credit decision making.

---

## Dataset

This project uses a publicly available Credit Risk dataset.

Dataset Characteristics:

* Total Records: 32,581
* Features: 12
* Target Variable: `loan_status`

Features include:

* Person Age
* Income
* Home Ownership
* Employment Length
* Loan Intent
* Loan Grade
* Loan Amount
* Interest Rate
* Credit History Length
* Previous Default Status

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading

Loaded dataset using Pandas.

### 2. Data Exploration

Performed exploratory analysis and visualizations.

### 3. Data Cleaning

Handled missing values.

### 4. Feature Engineering

Encoded categorical columns and scaled features.

### 5. Model Training

Implemented Logistic Regression.

### 6. Model Evaluation

Measured performance using:

* Accuracy Score
* Classification Report
* Confusion Matrix

---

## Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 83.7%    |

The model achieved good performance for predicting applicant creditworthiness.

---

## Visualizations

### Loan Status Distribution
![loan status distribution](image/loan_status_dist.png)

### Income Distribution

![income distribution](image/income_dist.png)

### Confusion Matrix

![confusion matrix](image/confusion_matrix.png)

### Feature Importance

![feature importance](image/feture_importance.png)

---

## Repository Structure

```text
Credit-Scoring-Model/
│
├── data/
├── images/
├── notebooks/
│   └── credit_scoring_model.ipynb
│
├── report/
│   └── Credit_Scoring_Report.pdf
│
├── README.md
└── requirements.txt
```


## Author

Haris Khan

Machine Learning Internship Project
