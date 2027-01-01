# Customer Churn Analysis & Prediction Using Python

## Project Overview

Customer churn is a major challenge for subscription-based businesses,
particularly in the telecommunications industry. Understanding why
customers leave and identifying customers who are likely to churn can
help businesses improve customer retention and reduce revenue loss.

This project explores customer churn using Python, statistical analysis
and machine learning. The objective is to identify key factors
associated with customer churn, build predictive models and translate
the findings into actionable business recommendations.

## Project Objectives

-   Explore customer demographics, services and billing behaviour.
-   Clean and prepare the dataset for analysis.
-   Identify patterns and factors associated with customer churn.
-   Perform statistical hypothesis testing to examine categorical
    associations.
-   Build and evaluate machine learning models to predict customer
    churn.
-   Apply SHAP analysis to interpret model predictions.
-   Develop data-driven recommendations to improve customer retention.

## Dataset Description

The project uses the Telco Customer Churn dataset.

-   **Dataset size:** 7,043 customer records and 21 columns.
-   **Target variable:** `Churn`.

The dataset contains customer demographics, account information,
subscribed services, billing details and churn status.

## Tools and Technologies

  Tool               Application
  ------------------ ------------------------------------
  Python             Data analysis and machine learning
  Pandas             Data manipulation and cleaning
  NumPy              Numerical computations
  Matplotlib         Data visualisation
  Seaborn            Statistical visualisation
  SciPy              Chi-square hypothesis testing
  Scikit-learn       Machine learning and evaluation
  SHAP               Model explainability
  Jupyter Notebook   Development environment

## Project Methodology

### 1. Data Cleaning and Preparation

-   Inspected dataset dimensions, columns and data types.
-   Checked for missing values and duplicate records.
-   Identified 11 blank values in the `TotalCharges` column.
-   Converted `TotalCharges` from object to numerical format.
-   Handled missing values and verified the cleaned dataset.
-   Confirmed that the final dataset contained 7,043 records and 21
    columns.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer characteristics
and churn distribution.

Key visualisations included:

-   Customer distribution by contract type.
-   Overall customer churn distribution.
-   Customer tenure versus churn.
-   Monthly charges versus churn.
-   Churn distribution by internet service.
-   Payment method and churn.
-   Online security and technical support analysis.
-   Customer demographics and churn.

**Initial findings:**

-   Overall customer churn rate was approximately 26.54%.
-   Month-to-month customers showed substantially higher churn.
-   Customers with shorter tenure were more likely to churn.
-   Electronic check users demonstrated higher observed churn.

### 3. Statistical Analysis

**Numerical correlation analysis**

Used a correlation heatmap to examine relationships between numerical
variables and the encoded churn target.

**Categorical association analysis**

Applied Chi-square tests of independence and Cramér's V to investigate
relationships between categorical variables and churn.

Applied Benjamini-Hochberg False Discovery Rate correction to account
for multiple statistical comparisons.

**Key findings:**

-   Contract had the strongest categorical association with churn
    (Cramér's V: 0.4101).
-   Online Security and Tech Support also showed notable associations.
-   Payment Method and Internet Service were important variables.
-   Gender and PhoneService did not show statistically significant
    associations after multiple-testing correction.

### 4. Machine Learning

Two classification algorithms were developed and evaluated.

**Logistic Regression**

-   Applied One-Hot Encoding to categorical variables.
-   Used StandardScaler for numerical features.
-   Implemented a preprocessing pipeline using ColumnTransformer.
-   Used an 80:20 stratified train-test split.
-   Applied class weighting to account for class imbalance.
-   Experimented with different classification thresholds.
-   Evaluated the final model at a 0.55 threshold.

**Random Forest Classifier**

-   Implemented an ensemble of 300 decision trees.
-   Applied class weighting.
-   Used a preprocessing pipeline.
-   Evaluated model performance on the testing dataset.
-   Extracted feature importance scores.

### 5. Model Explainability Using SHAP

Applied SHAP (SHapley Additive exPlanations) to understand the
contribution of individual features to Random Forest predictions.

Analyses included:

-   SHAP summary (beeswarm) plot.
-   SHAP feature importance bar chart.
-   Tenure dependence analysis.
-   Monthly charges dependence analysis.
-   Contract type dependence analysis.

**Key findings:**

-   Month-to-month contract was the strongest contributor to churn
    predictions.
-   Shorter tenure generally pushed predictions towards churn.
-   Fiber optic internet service showed positive contributions to churn
    predictions.
-   Absence of online security and technical support was associated with
    higher predicted churn.
-   Electronic check payment contributed positively to churn
    predictions.

## Model Performance Comparison

Both models were evaluated using accuracy, precision, recall, F1-score
and ROC-AUC.

  Evaluation Metric     Logistic Regression   Random Forest
  ------------------- --------------------- ---------------
  Accuracy                           75.37%          77.93%
  Precision                          52.51%          57.63%
  Recall                             75.40%          63.64%
  F1-score                           61.91%          60.48%
  ROC-AUC                            84.17%          83.40%

**Model observations:**

-   Random Forest achieved higher accuracy and precision.
-   Logistic Regression achieved higher recall, F1-score and ROC-AUC.
-   Logistic Regression identified a larger proportion of actual
    churners.
-   Logistic Regression was selected as the provisional preferred model
    for a retention-focused objective.

**Comparison note:** Logistic Regression was evaluated at a 0.55
classification threshold, while Random Forest used its default 0.50
threshold. Threshold-dependent metrics should therefore be interpreted
with this difference in mind. ROC-AUC is threshold-independent.

## Key Business Insights and Recommendations

**1. Contract Type**

Month-to-month customers had a churn rate of approximately 42.71%,
compared with 2.83% for two-year contract customers.

Recommendation: Explore incentives and benefits to encourage longer-term
customer commitments.

**2. Customer Tenure**

Customers with shorter relationships showed higher predicted churn risk.

Recommendation: Introduce onboarding support and targeted retention
programmes for newly acquired customers.

**3. Pricing and Billing**

MonthlyCharges and TotalCharges were important predictive features.

Recommendation: Review pricing satisfaction, perceived value and
affordability concerns.

**4. Additional Services**

Online Security and Tech Support were associated with customer churn
patterns.

Recommendation: Explore relevant service bundles and improved technical
support offerings.

**5. Payment Method**

Electronic check customers demonstrated a substantially higher observed
churn rate.

Recommendation: Investigate payment experience and encourage convenient
alternative payment methods where appropriate.

These recommendations represent opportunities for further investigation
and testing rather than proven causal interventions.

## Project Limitations

-   The analysis uses a single telecommunications customer dataset.
-   Feature importance and SHAP values explain predictive relationships,
    not causation.
-   Some numerical variables, such as tenure and TotalCharges, are
    related.
-   Model performance may vary on different customer populations.
-   Retention strategies require further testing to establish their
    actual business impact.

## Conclusion

This project demonstrates an end-to-end customer churn analysis
workflow, combining exploratory data analysis, statistical hypothesis
testing, machine learning and model explainability.

The findings highlight contract type, customer tenure, billing
characteristics and additional services as important areas for
understanding customer churn.

Logistic Regression provided stronger churn recall and ROC-AUC, while
Random Forest achieved higher accuracy and precision.

The analysis demonstrates how Python and machine learning can support
customer retention strategies by identifying potential churn patterns
and providing interpretable insights.

## Repository Structure

``` text
Customer-Churn-Analysis/
│
├── Customer_Churn_Analysis.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── model_comparison.csv
├── images/
│   ├── churn_distribution.png
│   ├── contract_churn.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── shap_summary.png
│   └── model_comparison.png
└── README.md
```

## Skills Demonstrated

Python \| Data Cleaning \| Exploratory Data Analysis \| Statistical
Hypothesis Testing \| Chi-square Test \| Cramér's V \| Data
Visualisation \| Feature Engineering \| One-Hot Encoding \| Logistic
Regression \| Random Forest \| Model Evaluation \| SHAP Explainability
\| Business Insights
