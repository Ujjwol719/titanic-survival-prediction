# Titanic Survival Prediction with scikit-learn

Predicting which passengers survived the Titanic using three machine learning models, built after completing the LinkedIn Learning course *Machine Learning with Scikit-Learn*.

## Dataset
`train.csv` from the Kaggle competition [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) (891 passengers).

## What I did
1. Explored the data with pandas (filtering, value counts, bar and pie charts)
2. Cleaned the data: filled missing ages, dropped unhelpful columns, encoded text as numbers
3. Split the data 80/20 into training and test sets
4. Trained and compared Logistic Regression, Decision Tree, and Random Forest
5. Built a scikit-learn pipeline that combines cleaning and modelling

## Results
| Model | Accuracy |
|---|---|
| Logistic Regression | 0.810 |
| Decision Tree | 0.799 |
| Random Forest | 0.799 |
| Random Forest (pipeline) | 0.804 |

Logistic regression performed best. All models were close, so a simple model works well on this small dataset.

## What I learned
- My first dataset had **data leakage** (Sex alone predicted survival perfectly), so I switched to the proper training data.
- More complex models are not always better.
- Pipelines make preprocessing repeatable and less error-prone.

## Tools
Python, pandas, matplotlib, scikit-learn, Google Colab

## Next steps
Cross-validation, hyperparameter tuning with GridSearchCV, and feature engineering.
