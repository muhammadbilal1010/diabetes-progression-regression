# Diabetes Progression Regression

Predict a quantitative measure of diabetes progression one year after baseline measurements.

Part of a bachelor-level machine learning projects collection by **Muhammad Bilal**.

## Dataset

Diabetes dataset (`sklearn.datasets.load_diabetes`): 442 patients, 10 baseline features (age, sex, BMI, blood pressure, blood serum measurements).

## Models

- Linear Regression
- Polynomial Regression (degree 2)
- Random Forest
- XGBoost
- MLP Neural Network

## Approach

- Train/test split (80/20) with a fixed random seed, so results are reproducible.
- Feature scaling (`StandardScaler`) for linear models and neural networks, which need it; tree-based models (Random Forest, XGBoost) use the original features.
- All models are evaluated on the same held-out test set for a fair comparison.

## How to run

```bash
pip install -r requirements.txt
python main.py
```

## Results

Real results from an actual local run of `main.py` are in [`results.md`](results.md). Best model by R2: Linear Regression. Run `python main.py` to reproduce them.

## Project structure

```
.
├── main.py            # training and evaluation code
├── requirements.txt   # Python dependencies
├── results.md         # real run output (where included)
└── README.md
```

## Author

Muhammad Bilal ([@muhammadbilal1010](https://github.com/muhammadbilal1010))
