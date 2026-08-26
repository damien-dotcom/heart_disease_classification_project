# Heart Disease Classification Project
## Problem
Predict whether a patient has heart disease or not using a dataset from UCI ML Repository (303 patients, 13 features).

## Approach
1. Manually analysed the relationship between the target and a few features using bar charts and a correlation matrix
2. Instantiated three baseline estimators using a function: logistic regression, K-Nearest Neighbors and Random Forest
3. Lightly tuned KNN baseline by hand, then Random Forest and logistic regression using RandomizedSearchCV and GridSearchCV
4. Evaluated the best performing (logistic regression) using cross-validation
5. Interpreted results via feature importance

## Metrics
| Model | AUC-ROC | Precision (Bad) | Recall (Bad) |
|---|---|---|---|
| Random Forest (RandomizedSearchCV) | 0.93 | 0.85 | 0.91 |
| Logistic Regression (GridSearchCV) | 0.93 | 0.88 | 0.91 |

## Key Findings
1. 'Sex' exhibited the largest negative coefficient; as its value shifted towards female, the model's probability of predicting positive decreased significantly
2. 'Thal' was the second highest, also exerting a negative influence on the results  

## Results
Unable to reach 95% accuracy at prediction as a proof of concept. Bottlenecked at 0.86.

## Conclusion and Project Status
- This model's performance capped below the required threshold, so the project could not meet the criteria necessary to be deployed.
- To proceed further, future iterations should focus on getting some more data and removing some irrelevant features.