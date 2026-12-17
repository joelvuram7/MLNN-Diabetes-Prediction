# Diabetes Prediction Using Random Forest and XGBoost

## MSc Data Science – Machine Learning and Neural Networks Assignment

**Student Name:** Vuram Joel  
**Student ID:** 25011350  
**University:** University of Hertfordshire

## 1. Project Overview

This project focuses on predicting diabetes using machine learning classification algorithms. Two AI tools, ChatGPT and Claude, were used to support data preparation, exploratory data analysis, model development and evaluation.

## 2. Dataset

The project uses the `MLNN_assignment_data_2026A.xlsx` dataset.

The dataset contains eight input features:

- Pregnancies
- Glucose
- Blood pressure
- Skin thickness
- Insulin
- BMI
- Diabetes pedigree function
- Age

The target variable is `outcome`, representing diabetic (1) and non-diabetic (0) cases.

## 3. Machine Learning Algorithms

The following algorithms were implemented:

- Random Forest Classifier
- XGBoost Classifier

Both models were evaluated using 80:20 and 70:30 stratified train-test splits.

## 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrices
- Feature importance

Hyperparameter tuning was performed using stratified cross-validation.

## 5. Repository Contents

| File | Description |
|---|---|
| `ChatGPT_Analysis.ipynb` | ChatGPT-generated analysis and model implementation |
| `Claude_Analysis.ipynb` | Corrected Claude analysis and model implementation |
| `MLNN_assignment_data_2026A.xlsx` | Original dataset |
| `diabetes_cleaned_for_ml.csv` | Cleaned dataset used for modelling |

## 6. How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Download the required notebook from this repository.
3. Upload the notebook to Google Colab.
4. Upload the required dataset files when prompted.
5. Run the notebook cells from beginning to end.

Check the dataset filenames in the notebook before running.

## 7. Purpose

This assignment compares the performance of Random Forest and XGBoost models and evaluates the usefulness and reliability of AI-generated machine learning workflows.

**Note:** This project is for academic purposes and is not intended for clinical diagnosis.
