# Walmart Sales: Linear Regression

Predicting weekly sales for 45 Walmart stores, comparing linear regression with a random forest.

## Data

The [Walmart dataset](https://www.kaggle.com/datasets/yasserh/walmart-dataset) from Kaggle has one row per store per week, from February 2010 to October 2012. The features are store, holiday flag, temperature, fuel price, CPI and unemployment.

## Setup

1. Install [uv](https://docs.astral.sh/uv/), then run `uv sync`.
2. Download the dataset and save the CSV as `data/Walmart_Sales.csv`.
3. Open `notebooks/walmart_sales.ipynb`, select the `.venv` kernel and run all cells.

## Approach

- Give each store its own 0/1 column.
- Train on the first 70% of weeks and test on the rest.
- Run each model with and without a standard scaler.

## Results

| Model | Standard scaler | MAE | RMSE | RMSE/MAE |
|---|---|---|---|---|
| Linear regression | No | $124,648 | $156,659 | 1.26 |
| Linear regression | Yes | $124,648 | $156,659 | 1.26 |
| Random forest | No | $169,192 | $242,005 | 1.43 |
| Random forest | Yes | $169,833 | $242,755 | 1.43 |

Linear regression performed best, and scaling made no real difference.
