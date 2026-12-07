# Diabetes Progression Prediction Using Machine Learning

## Project Overview

This project explores regression techniques to predict diabetes disease progression using the Diabetes dataset available in Scikit-learn.

The objective is to understand and compare different regression algorithms, evaluate their performance, and identify the model that performs best on the test dataset.

**Note:** This project predicts a quantitative measure of disease progression. It is not designed to diagnose diabetes.

## Dataset

- Source: Scikit-learn Diabetes Dataset
- Total observations: 442
- Input features: 10
- Target variable: Quantitative measure of disease progression one year after baseline.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Machine Learning Workflow

1. Data loading and exploration
2. Feature and target separation
3. Train-test splitting
4. Linear Regression
5. Ridge Regression
6. Lasso Regression
7. ElasticNet Regression
8. Hyperparameter tuning using GridSearchCV
9. Model evaluation and comparison
10. Actual vs. predicted visualisation

## Model Performance

The models were evaluated using MAE, MSE, RMSE and R² score.

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Linear Regression | 42.79 | 2900.19 | 53.85 | 0.4526 |
| Ridge Regression | 43.00 | 2856.49 | 53.45 | 0.4609 |
| Lasso Regression | 42.85 | 2798.19 | 52.90 | 0.4719 |
| ElasticNet | 43.01 | 2855.16 | 53.43 | 0.4611 |

## Key Findings

- Lasso Regression achieved the lowest RMSE and MSE among the four models.
- Lasso also achieved the highest R² score of approximately 0.472.
- Ridge and ElasticNet showed slightly better performance than the baseline Linear Regression model on RMSE and R².
- Hyperparameter tuning using GridSearchCV helped identify suitable regularisation parameters.

## Conclusion

This project helped me understand the practical implementation of regression algorithms, regularisation techniques, model evaluation metrics and hyperparameter tuning.

The results show that Lasso Regression performed best among the four tested models on this particular train-test split.

## Future Improvements

- Experiment with Decision Tree and Random Forest Regression.
- Perform more extensive hyperparameter tuning.
- Compare cross-validation scores across models.
- Explore feature importance and model interpretability.

---

**Project Type:** Beginner Machine Learning Project  
**Domain:** Healthcare Data / Regression
