# Maternal-Mortality-Risk-Modeling-with-Demographic-and-Health-Survey-Data

## Overview

Maternal mortality remains one of the most pressing global public health challenges, particularly in low- and middle-income countries where access to quality maternal healthcare is limited. Early identification of high-risk pregnancies is essential for reducing preventable maternal deaths and improving healthcare interventions.

This project applies data science, machine learning, and public health analytics to model maternal mortality risk using a realistic synthetic Demographic and Health Survey (DHS)-style dataset. The analysis investigates how demographic, socioeconomic, reproductive, healthcare-access, and clinical factors influence maternal mortality risk and builds predictive models capable of identifying vulnerable populations.

The project demonstrates an end-to-end public health data science workflow, including exploratory data analysis (EDA), data preprocessing, class imbalance handling, predictive modeling, model evaluation, feature importance analysis, and public health interpretation.


## Objectives

The primary objectives of this project are to:

Analyze determinants associated with maternal mortality risk
Explore demographic and healthcare disparities affecting maternal outcomes
Build predictive machine learning models for maternal risk classification
Evaluate the predictive performance of multiple ML algorithms
Identify key factors contributing to elevated maternal mortality risk
Support evidence-based maternal healthcare decision-making


## Problem Statement

Maternal mortality is influenced by a complex interaction of:

Limited antenatal care utilization
Poor healthcare accessibility
Socioeconomic inequality
Pregnancy-related complications
Underlying maternal health conditions

Traditional maternal health surveillance often struggles to proactively identify high-risk individuals. This project explores how machine learning techniques can assist in predicting maternal mortality risk and improving maternal health interventions.


## Dataset Description

This project uses a synthetic DHS-style maternal health dataset designed to simulate realistic public health survey structures while remaining safe for open-source publication.

Dataset Characteristics
Observations: 12,000 maternal records
Features: 26 variables
Format: CSV / Excel
Type: Synthetic DHS-style public health data
Included Variables
Demographic Features
Age
Region
Residence Type (Urban/Rural)
Marital Status
Education Level
Employment Status
Socioeconomic Indicators
Household Wealth Index
Health Insurance Status
Transportation Access
Reproductive Health Features
Number of Pregnancies
Parity
Age at First Birth
Birth Interval
Antenatal Care Visits
Skilled Birth Attendance
Place of Delivery
Clinical & Health Indicators
BMI
Anemia Status
Hypertension
Diabetes
Hemorrhage History
Environmental Factors
Water Source
Sanitation Type
Distance to Health Facility
Target Variable

maternal_mortality_risk

0 → Low Risk
1 → High Maternal Mortality Risk


## Methodology

### 1. Data Collection

A realistic synthetic dataset was generated to mimic Demographic and Health Survey (DHS) maternal health structures.

### 2. Data Cleaning & Quality Assessment


#### The project performs:

Missing value assessment
Duplicate detection
Data type validation
Descriptive statistical analysis

### 3. Exploratory Data Analysis (EDA)

EDA is conducted to understand maternal mortality patterns and healthcare inequalities.


### Visualizations include:

Maternal mortality risk distribution
Maternal age distribution
Antenatal care visits vs mortality risk
Education level disparities
Wealth index analysis
Regional maternal risk comparison
Correlation heatmaps


### 4. Feature Engineering & Preprocessing


## Preprocessing steps include:

Label encoding categorical variables
Feature-target separation
Train-test splitting
Class imbalance correction using SMOTE


### 5. Machine Learning Modeling

Three machine learning models were implemented:

Logistic Regression

Used as an interpretable baseline classification model.

Random Forest Classifier

Used for nonlinear relationships and feature importance analysis.

Gradient Boosting Classifier

Used to improve predictive performance through ensemble learning.



### 6. Model Evaluation

Models are evaluated using:

Accuracy
Precision
Recall
F1 Score
ROC-AUC Score
Confusion Matrix
ROC Curve


### 7. Feature Importance Analysis

Feature importance is analyzed to identify the strongest predictors of maternal mortality risk.

Technologies Used
Programming Language
Python
Data Science Libraries
Pandas
NumPy
Matplotlib
Scikit-learn
Seaborn
Imbalanced-learn (SMOTE)


## Project Structure

Maternal-Mortality-Risk-Modeling-with-Demographic-and-Health-Survey-Data/
│
├── data/
│   ├── maternal_mortality_dhs_synthetic_dataset.csv
│
├── notebooks/
│
├── outputs/
│   ├── maternal_mortality_predictions.csv
│   ├── figures/
│
├── src/
│   ├── maternal_mortality_model.py
│
├── README.md
│
└── requirements.txt


### Installation

Clone the repository:

git clone https://github.com/yourusername/Maternal-Mortality-Risk-Modeling-with-Demographic-and-Health-Survey-Data.git

Navigate into the project folder:

cd Maternal-Mortality-Risk-Modeling-with-Demographic-and-Health-Survey-Data

Install dependencies:

pip install -r requirements.txt
Usage

Run the project:

python maternal_mortality_model.py

The script will:

Load the synthetic DHS dataset
Perform EDA
Train machine learning models
Evaluate performance
Generate visualizations
Export prediction results
Sample Outputs

### The project generates:

Visualizations
Risk distribution plots
Correlation heatmaps
Maternal age distributions
Healthcare disparity charts
ROC Curves
Confusion matrices
Feature importance charts
Exported Results
maternal_mortality_predictions.csv

Contains:

Actual maternal risk
Predicted maternal risk
Prediction probabilities
Key Public Health Insights

This project highlights several important maternal health findings:

Limited antenatal care utilization may increase maternal mortality risk
Healthcare accessibility barriers influence maternal vulnerability
Maternal anemia, hypertension, and hemorrhage history significantly contribute to elevated risk
Education and household wealth disparities influence maternal health outcomes
Predictive analytics may support early maternal risk detection and targeted interventions
Future Improvements

Potential enhancements include:

Integration of real DHS data
Explainable AI using SHAP values
Hyperparameter optimization
Geographic maternal risk mapping
Deep learning approaches
Maternal mortality time-series forecasting
Dashboard deployment using Streamlit
Ethical Considerations

This project uses fully synthetic data and does not contain real patient information.

The work is intended strictly for:

Educational purposes
Public health analytics
Research demonstration
Data science portfolio development


### Author

Joshua Joan

Data Scientist | Public Health Analytics | Machine Learning


If you found this project useful, consider giving the repository a ⭐.
