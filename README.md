# House Price Prediction

Predict house prices with linear regression. The model explains about 65% of the variance in prices on the test set (R² = 0.653).

<p align="center">
  <img src="images/actual-vs-predicted.png" alt="Actual vs predicted house prices" width="600">
</p>
## Overview

The data is a housing dataset with 545 houses and 13 columns, with no missing values. The target is `price`. The features include area, bedrooms, bathrooms, stories, parking, yes/no columns such as main road access and air conditioning, and furnishing status. Categorical columns are one-hot encoded and a linear regression model is trained on 80% of the data.

## Results

Test set: 109 houses (20% split, `random_state=42`).

| Metric | Value |
|---|---|
| MAE | 970,043 |
| MSE | 1.754 × 10¹² |
| R² | 0.653 |

On average, a predicted price is about 970,043 away from the actual price (in the same units as the `price` column). The largest positive coefficients are for bathrooms, air conditioning, hot water heating, preferred area and number of stories. Unfurnished houses have the most negative coefficient.

Limitation: linear regression assumes a straight-line relationship, and the plot shows larger errors for expensive houses. An R² of 0.653 means about a third of the variation in price is not explained by the model.

## Approach

- Separate the target `price` from the 12 input features.
- One-hot encode the categorical columns with `pd.get_dummies(drop_first=True)`, which gives 13 numerical features.
- Split the data into 80% training and 20% testing sets.
- Train a scikit-learn `LinearRegression` model.
- Evaluate with MAE, MSE and R², plot actual vs predicted prices and area vs price.
- Interpret the coefficients and the intercept.

<p align="center">
  <img src="images/area-vs-price.png" alt="Area vs actual and predicted price" width="600">
</p>
## Project structure

```
.
├── data/
│   └── housing.csv
├── images/
│   ├── actual-vs-predicted.png
│   └── area-vs-price.png
├── notebooks/
│   └── house-price-prediction.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally

```bash
git clone https://github.com/anuragduttaind/house-prices.git
cd house-prices
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/house-price-prediction.ipynb
```

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter
