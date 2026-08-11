# BCG Data Science Job Simulation

## Overview

This repository contains my work completed as part of the **BCG Data Science Job Simulation** on **Forage**.

The project focuses on analysing customer churn for an energy company and using data science techniques to investigate potential factors associated with customer churn.

The simulation follows a practical data science workflow, from understanding the business problem and exploring the data to feature engineering, predictive modelling, and communicating business insights.

---

## Business Problem

The client is concerned about customer churn and wants to understand the factors that may be contributing to customers switching energy providers.

One of the key hypotheses investigated during the project was whether **price sensitivity** could be an important factor influencing customer churn.

The objective was to analyse customer and pricing data, identify meaningful patterns, build a predictive model, and translate the findings into actionable business recommendations.

---

## Project Work

### 1. Exploratory Data Analysis

The datasets were explored to understand:

- Data types and structure
- Customer characteristics
- Consumption patterns
- Pricing variables
- Customer churn distribution
- Distributions of numerical variables
- Potential outliers and skewed variables
- Relationships between churn and different customer characteristics

Python was used to perform descriptive analysis and create visualisations.

---

### 2. Feature Engineering

Additional features were developed to capture different aspects of customer behaviour and value, including:

- Price variation
- Consumption changes
- Forecasted consumption behaviour
- Product engagement
- Customer margin and value
- Tenure-related information

These engineered features were used to provide additional information for the predictive modelling stage.

---

### 3. Predictive Modelling

A **Random Forest Classifier** was trained to predict customer churn.

The modelling process included:

- Preparing the feature matrix and target variable
- Splitting the dataset into training and testing sets
- Training a Random Forest model
- Generating churn predictions
- Evaluating model performance
- Analysing feature importance

---

### 4. Model Evaluation

The model was evaluated using multiple classification metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

Multiple metrics were considered because customer churn is an imbalanced classification problem.

---

### 5. Feature Importance

Feature importance was analysed to identify which variables contributed most to the Random Forest's predictions.

This provided useful direction for understanding which customer characteristics may be associated with churn and which areas may require further investigation.

Importantly, feature importance indicates predictive usefulness and does not by itself establish a causal relationship with customer churn.

---

## Key Insights

The analysis indicated that:

- Customer churn represents a relatively small proportion of the overall customer base.
- Consumption, customer margins, forecasted usage, tenure, and pricing-related variables provide useful information for churn analysis.
- Several consumption-related variables showed skewed distributions and potential outliers during exploratory analysis.
- The Random Forest model was able to identify patterns associated with customer churn.
- Feature importance can help prioritise variables for further business investigation.
- Pricing should continue to be investigated as a potential churn driver, but the analysis does not establish that price is the sole or primary causal factor.

---

## Business Recommendations

Based on the analysis, potential next steps include:

1. **Target high-risk customers**

   Use churn predictions to identify customers who may be more likely to leave and prioritise them for retention activities.

2. **Investigate price sensitivity**

   Further analyse pricing behaviour across different customer segments to understand whether specific groups are particularly sensitive to price changes.

3. **Improve the predictive model**

   Experiment with different algorithms, feature-selection approaches, class-imbalance techniques, and prediction thresholds to improve churn detection.

4. **Measure business impact**

   Evaluate whether targeted retention campaigns improve customer retention and generate more value than the associated retention or discount costs.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Random Forest
- Exploratory Data Analysis
- Feature Engineering
- Predictive Modelling

---

## Repository Structure

```text
BCG_DATA_SCIENCE/
│
├── BCG_EDA.ipynb
├── clean_data_after_eda.csv
├── client_data.csv
├── data_for_predictions.csv
├── price_data.csv
└── README.md