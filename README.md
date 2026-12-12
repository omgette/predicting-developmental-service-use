# Predicting Developmental Service Use Among U.S. Children With Developmental Disabilities

## Project Overview
This project uses machine learning to look at whether demographic, developmental, and healthcare-related characteristics can predict current use of special developmental services among U.S. children with developmental disabilities.

The study uses data from the **2023 National Survey of Children's Health (NSCH)** and compares logistic regression and random forest models.

## Dataset
- **Source:** [2023 National Survey of Children's Health](https://www.census.gov/programs-surveys/nsch/data/datasets.html)
- **Original dataset:** 55,162 observations
- **Final study population:** 8,507 children
- **Outcome:** Whether the child is currently receiving special developmental services.

## Methods
The analysis included:
- Data cleaning and selection of children with at least one of the selected developmental conditions.
- Missing-value imputation and categorical variable encoding.
- An 80/20 stratified train-test split.
- Five-fold stratified cross-validation.
- Comparison of a baseline classifier, logistic regression, and random forest.

## Results

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 67.45% | 67.10% |
| Precision | 68.81% | 70.43% |
| Recall | 63.12% | 58.27% |
| F1 Score | 65.84% | 63.78% |
| ROC-AUC | 0.7450 | 0.7442 |

Both machine learning models performed better than the baseline. Logistic regression had slightly higher overall test performance, while random forest had higher precision and specificity.

Child age was the most influential predictor in the logistic regression permutation importance analysis.

## Conclusion
The results suggest that demographic, developmental, and healthcare-related characteristics can help predict current developmental service use. However, model performance was moderate, and the findings shouldn't be interpreted as identifying unmet service needs or determining whether a child requires services.

## Limitations
- The analysis uses parent- or caregiver-reported survey data.
- Survey weights and the complex survey design were not incorporated.
- The models predict reported service use, not clinical need.
- Some potentially relevant variables were excluded due to missing data.

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, and Seaborn.
