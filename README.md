# House Price Regression

A Jupyter notebook that predicts house prices from tabular features and compares ordinary least squares with Lasso and Ridge regression.

## What the notebook does

- Explores the data, encodes categorical variables, and uses the interquartile range to identify and remove price outliers.
- Examines correlations and mutual information, scales features, and reduces dimensionality with PCA.
- Evaluates regression models with MAE, MSE, MAPE, and R² and plots actual versus predicted prices.

The notebook includes saved exploratory scores. Its PCA uses the target and is fitted before the split, so the scores are affected by data leakage.

## Run locally

Download `kc_house_data.csv` and place it in the repository root. An existing `house_prices.csv` in the same folder also works. [King County house sales dataset](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)

Start JupyterLab in the repository root and run the notebook from top to bottom. [House Price Regression](house-price-regression.ipynb)

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
jupyter lab
```
