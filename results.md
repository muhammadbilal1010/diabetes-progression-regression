# Results

Real output from running `python main.py` locally (scikit-learn/XGBoost, fixed random seed 42). Re-running may give slightly different numbers with different library versions.

```text
Dataset shape: (442, 10)
| Model                            |     R2 |     MAE |       MSE |    RMSE |
|:---------------------------------|-------:|--------:|----------:|--------:|
| Linear Regression                | 0.4526 | 42.7941 | 2900.1936 | 53.8534 |
| Random Forest                    | 0.4341 | 44.5784 | 2998.3409 | 54.7571 |
| MLP Neural Network               | 0.4211 | 42.8178 | 3067.2289 | 55.3826 |
| Polynomial Regression (degree 2) | 0.4156 | 43.5817 | 3096.0283 | 55.6420 |
| XGBoost                          | 0.3744 | 45.9632 | 3314.2690 | 57.5697 |

Best model by R2: Linear Regression
```
