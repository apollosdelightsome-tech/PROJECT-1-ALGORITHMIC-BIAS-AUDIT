# Project 1: Algorithmic Bias Audit

**Student:** Delightsome Adesuyi  
**Lecturer:** MR SOLOMON OKPAKO

## Project Overview
This project examines potential algorithmic bias in an income prediction model using the Adult Census Income Dataset.

The objective is to identify demographic disparities and evaluate the fairness of machine learning predictions.

## Dataset
Adult Census Income Dataset (UCI Machine Learning Repository).

## Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Fairlearn
- Matplotlib
- Seaborn

## Model
Random Forest Classifier.

## Fairness Metrics
The audit evaluates:
- Disparate Impact Ratio
- Demographic Parity Difference
- Equalized Odds Difference

## Key Findings
The baseline model achieved 85.43% accuracy.

The audit identified differences in prediction outcomes across the demographic groups represented by sex and race.

- Sex Disparate Impact Ratio: 0.251
- Race Disparate Impact Ratio: 0.163
- Sex Demographic Parity Difference: 0.164
- Race Demographic Parity Difference: 0.233
- Sex Equalized Odds Difference: 0.126
- Race Equalized Odds Difference: 0.314

These findings indicate potential fairness concerns requiring further investigation.

## Conclusion
The audit demonstrates why predictive accuracy alone is insufficient when evaluating AI systems used in consequential decisions.

Further investigation and bias mitigation are recommended before considering deployment in employment-related settings.

## Author
Delightsome Adesuyi
