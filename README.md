Project Overview

This project aims to predict the risk of heart disease using patient data and to identify key features contributing to the risk.

Key steps include:

1. Exploratory Data Analysis (EDA):

• Distribution of numeric and categorical variables

• Correlation heatmap to identify relationships among features

• Detection of outliers and anomalies

2. Data Preprocessing:

• Handling categorical variables:

- ChestPainType, RestingECG, Sex, ExerciseAngina → One-Hot Encoding

- ST_Slope → Label Encoding

• Scaling numeric variables: Age, RestingBP, Cholesterol, MaxHR, Oldpeak

3. Feature Analysis:

• Correlation matrix to detect multicollinearity

• Feature importance evaluation

4. Machine Learning Modeling:

• Models used: Logistic Regression, K-Neighbors Classifier

• Evaluation metrics: Accuracy, Precision, Recall, F1-score, ROC-AUC

5. Prediction:

• The pipeline outputs predicted probabilities and binary classifications for heart disease risk.

• Threshold tuning can be applied based on model performance and use case.
The pipeline outputs predicted probabilities and binary classifications for heart disease risk.

Threshold tuning can be applied based on model performance and use case.
