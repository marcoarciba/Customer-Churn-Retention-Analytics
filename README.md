# Customer Churn Prediction & Retention Decision Framework

**Customer Analytics, Predictive Modeling, and Retention Decision Support**

---

## Executive Summary

Customer churn is one of the most significant revenue risks faced by subscription-based businesses. Acquiring new customers is often substantially more expensive than retaining existing ones, making early churn identification a critical business capability.

This project developed a predictive analytics framework designed to identify customers at risk of cancellation while generating actionable business insights that support targeted retention strategies.

Using machine learning, customer segmentation, and exploratory analytics, the solution transforms customer data into retention-focused business decisions. Beyond prediction, the project seeks to understand *why* customers churn and what actions could help reduce customer attrition.

---

# Business Problem

Telecommunication companies face ongoing customer attrition that directly impacts:

- Revenue generation
- Customer Lifetime Value (CLV)
- Marketing efficiency
- Customer acquisition costs
- Long-term customer growth

The challenge is not only identifying customers who are likely to churn, but also understanding:

- Which customer segments are most vulnerable.
- What factors drive cancellation behavior.
- How retention resources should be prioritized.
- Which business interventions have the greatest potential impact.

The objective of this project was to build an interpretable machine learning solution capable of supporting customer retention decisions.

---

# Business Objectives

This project was designed to answer the following questions:

1. Which customers have the highest probability of churn?
2. What attributes are most strongly associated with customer attrition?
3. Which customer segments should receive retention investments?
4. How can data support retention-focused business decisions?

---

# Solution Overview

The solution combines:

## Data Preparation

- Data cleaning
- Missing value treatment
- Feature engineering
- Customer profiling
- Data validation

## Exploratory Analytics

- Churn distribution analysis
- Customer behavior analysis
- Segment exploration
- Risk factor identification

## Customer Segmentation

Customers were analyzed according to:

- Contract type
- Customer tenure
- Monthly charges
- Payment methods
- Service adoption behavior

## Predictive Modeling

Several machine learning models were evaluated:

- Logistic Regression
- Random Forest
- XGBoost

The objective was to compare predictive performance while maintaining enough transparency to support business decision-making.

---

# Methodology

## Data Understanding

The dataset includes customer demographic information, subscribed services, billing characteristics, contract structures, and cancellation outcomes.

The analysis focused on identifying variables associated with customer churn and understanding behavioral patterns that could be addressed through retention initiatives.

## Exploratory Data Analysis (EDA)

EDA was conducted to:

- Explore churn distribution
- Detect high-risk customer groups
- Identify predictive variables
- Understand relationships between customer behavior and churn

## Feature Engineering

Additional transformations were performed to improve model performance and represent customer behavior more effectively.

## Model Development

Three supervised learning algorithms were trained and evaluated:

### Logistic Regression

Selected as the final model due to its combination of:

- Predictive performance
- Explainability
- Ease of deployment
- Business transparency

### Random Forest

Used to evaluate nonlinear relationships and variable importance.

### XGBoost

Included as a high-performance gradient boosting benchmark.

---

# Model Evaluation

## Logistic Regression

The selected Logistic Regression model achieved:

| Metric | Value |
|----------|-----------:|
| Accuracy | 80.38% |
| Precision | 64.76% |
| Recall | 57.49% |
| F1 Score | 60.91% |
| ROC-AUC | 0.836 |

### Why Logistic Regression?

Although Random Forest and XGBoost were evaluated, Logistic Regression produced the strongest balance between predictive capability and interpretability.

For retention use cases, understanding *why customers are likely to churn* is often as important as identifying *which customers are at risk*. Logistic Regression provided both strong predictive performance and explainable insights for business stakeholders.

---

# Key Findings
## Key Churn Drivers

The selected Logistic Regression model identified several variables strongly associated with customer churn and retention behavior.

![Feature Importance](images/feature_importance.png)

The analysis revealed that month-to-month contracts, short customer tenure, and electronic check payment methods were among the strongest churn indicators, while long-term contracts, technical support, and security-related services were associated with stronger retention.

## High-Risk Segments

The strongest churn indicators were:

- New customers with short tenure.
- Customers on month-to-month contracts.
- Customers using Electronic Check payment methods.

## Lower-Risk Segments

Customers showing stronger retention patterns included:

- Long-tenure customers.
- Customers with two-year contracts.
- Customers subscribed to Online Security services.
- Customers subscribed to Technical Support services.

---

# Recommended Business Actions

## 1. New Customer Retention Program

### Observation

Customer churn is significantly higher during the initial stages of the customer lifecycle.

### Recommended Actions

- Structured onboarding processes.
- Early customer engagement initiatives.
- Retention incentives during the first months.
- Proactive customer success interactions.

---

## 2. Contract Strategy Optimization

### Observation

Month-to-month contracts exhibit significantly higher churn risk.

### Recommended Actions

- Incentivize annual and multi-year agreements.
- Offer loyalty benefits tied to contract duration.
- Design retention campaigns targeting short-term contracts.

---

## 3. Payment Method Intervention

### Observation

Electronic Check customers show elevated churn rates.

### Recommended Actions

- Encourage migration toward automatic payment methods.
- Improve payment experience and communication.
- Target at-risk payment groups with proactive outreach.

---

## 4. Service Adoption Strategy

### Observation

Online Security and Technical Support services appear strongly associated with customer retention.

### Recommended Actions

- Increase adoption of support-related services.
- Bundle retention-oriented products.
- Promote value-added services during onboarding.

---

# Business Impact

If deployed operationally, the framework could support:

- Earlier identification of customers at risk of churn.
- Better allocation of customer retention budgets.
- Improved campaign targeting.
- Increased Customer Lifetime Value.
- Reduced customer acquisition costs through improved retention performance.
- More efficient use of customer success resources.

Rather than applying retention efforts uniformly across the customer base, organizations can focus resources on those customers with the highest probability of cancellation and greatest business value.

---

# Skills Demonstrated

## Data Science

- Predictive Modeling
- Machine Learning
- Classification
- Model Evaluation

## Analytics

- Customer Analytics
- Churn Analysis
- Customer Segmentation
- Business Intelligence

## Statistics

- Logistic Regression
- ROC Analysis
- Feature Engineering
- Performance Evaluation

## Business Analytics

- Customer Retention Strategy
- Decision Support
- Customer Lifetime Value
- Data-Driven Decision Making

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- Google Colab

---

# Future Improvements

Potential future enhancements include:

- Customer Lifetime Value (CLV) integration.
- Retention recommendation engine.
- Explainable AI modules.
- Real-time churn monitoring.
- Automated scoring pipelines.
- MLOps deployment.
- Retention campaign impact evaluation through experimentation.

---

# Author

**Marco Arciba**  
**Senior Data Scientist | Forecasting, Decision Science, Industrial AI & Optimization**

*Turning Data into Business Decisions*
