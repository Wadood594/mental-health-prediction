# Mental Health Prediction

A regression project built with Python and scikit-learn.

## Workflow
1. Preprocess the data with a scikit-learn pipeline
2. Split it into training and testing sets
3. Train regression models, starting with Linear Regression
4. Compare them using R², MSE, MAE and RMSE

## Results
| Model | Train R² | Test R² |
|---|---|---|
| Linear Regression | 0.73 | 0.73 |
| Best model | 0.96 | 0.87 |

Best model on test data: **MAE 0.34, MSE 0.21, RMSE 0.46**.

The gap between training and testing R² suggests the best model overfits somewhat.

## How to run
    pip install -r requirements.txt
    jupyter notebook

Then open the project notebook and run all cells. The dataset must be available at the path used in the notebook.

## Future work
- Reduce overfitting with hyperparameter tuning
- Check performance with cross-validation

## Disclaimer
This is a learning project, not a diagnostic tool.
