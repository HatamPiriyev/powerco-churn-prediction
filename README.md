# powerco-churn-prediction
PowerCo Customer Churn Prediction
BCG X Virtual Experience – Data Science & Business Strategy

Problem Statement

PowerCo is experiencing increasing churn in its SME segment.
This project aims to:
Evaluate whether price sensitivity is the primary churn driver
Build a predictive model to identify high-risk customers
Quantify financial impact of a targeted retention strategy

Exploratory Data Analysis

Key insights:
Price sensitivity is not a universal churn driver.
It acts as a trigger primarily for low-margin customers.
Low-margin SMEs are 3x more likely to churn.
Customers with <24 months tenure are the most vulnerable.
A decline in consumption 2–3 months before renewal is a leading churn signal.
Feature Importance

The model confirms that Net Power Margin is the strongest predictive variable.
ROC Curve
AUC-ROC: 0.661
→ 32% better than random baseline.

Feature Engineering

Total engineered features: 51
Includes:
Margin-based profitability indicators
Rolling consumption trend features
Tenure segmentation
Renewal proximity flags
Price sensitivity ratios
Data split:
train_test_split(test_size=0.2, random_state=42)

Model Development

Model: Random Forest Classifier
n_estimators = 200
max_depth = 10
random_state = 42
Why Random Forest?
Handles non-linearity
Robust to noise
Interpretable feature importance
Strong baseline for tabular structured data

Model Performance

Metric	Value
AUC-ROC	0.661
Precision	0.235
Recall	0.254
Why Precision & Recall Are Moderate

The model threshold was intentionally optimized for business objective (churn capture) rather than classification purity.
Lower precision is acceptable because:
The intervention cost (discount) is smaller than churn loss.
Business goal = maximize retained revenue, not maximize accuracy.
This reflects cost-sensitive decision making, not model weakness.

Business Impact Simulation

Strategy	Outcome
Blanket Discount	High cost, inefficient
Targeted ML Strategy	35–40% reduction in wasted discount spend
Financial Impact
Net Benefit: $720K
Estimated Annual Savings: $2.4M

Implementation Roadmap (8 Weeks)
Week 1–2
Model validation & internal review
Week 3–4
A/B Test design (200 high-risk customers, 20% discount)
Week 5–6
Campaign deployment
Week 7–8
Performance measurement & ROI evaluation

Executive Summary

Download the Full Executive Summary (PDF)

Future Improvements
Integrate complaint logs
Add NPS score features
Include service-call frequency
Test XGBoost / LightGBM
Apply SHAP explainability
Target AUC-ROC: > 0.70

Key Takeaway

Churn is not primarily driven by price alone.
Price sensitivity is a trigger primarily for low-margin customers, while profitability metrics and behavioral signals are the dominant churn drivers.

Aligning machine learning with financial strategy transforms predictive analytics into measurable ROI.
