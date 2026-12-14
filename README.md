# Housing Price Prediction

This project is a data analysis and linear regression exercise using the `Housing.csv` dataset. The notebook explores the data, visualizes feature distributions and relationships, and builds a multiple linear regression model to predict house prices.

## Files

- `main.ipynb`: data inspection, EDA, preprocessing, and regression model
- `Housing.csv`: source dataset
- `Housing.xlsx`: Excel copy of the source data created by the notebook
- `catcols_plot/`: count plots for categorical columns
- `numcols_plot/`: distribution plots for numerical columns
- `corr_heatmap/`: correlation heatmap
- `targetdist_plot/`: target variable distribution

## Dataset

The dataset contains 545 rows and 13 columns. The target is `price`.

Numerical columns:

- `price`
- `area`
- `bedrooms`
- `bathrooms`
- `stories`
- `parking`

Categorical columns:

- `mainroad`
- `guestroom`
- `basement`
- `hotwaterheating`
- `airconditioning`
- `prefarea`
- `furnishingstatus`

The data has no missing values or duplicate rows.

## Work Done

The notebook includes:

- Loading and inspecting the CSV file
- Checking shape, data types, missing values, and duplicates
- Checking for possible placeholder values
- Summary statistics
- Histograms and KDE plots
- Count plots for categorical variables
- A correlation heatmap
- A train/test split
- One-hot encoding of categorical variables
- Standardization of numerical variables
- A multiple linear regression model
- R2, MAE, and RMSE evaluation
- Created a actual vs prediced plot which gives an idea of the hit rate of model
- Created linear regression coeff histogram plot

## Multiple Linear Regression

The model uses all remaining columns as input features and `price` as the target:

```python
X = df.drop(columns="price")
y = df["price"]
```

The preprocessing pipeline treats numerical and categorical columns differently:

- Numerical columns are standardized with `StandardScaler`
- Categorical columns are converted using `OneHotEncoder`
- The final estimator is `LinearRegression`

The split is 80% training data and 20% test data.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

Standardization is optional for ordinary linear regression, but it is included here as part of the preprocessing pipeline. It is useful when comparing coefficients or switching to regularized models such as Ridge or Lasso. The scaler is fitted only on training data.

## Evaluation Metrics

The notebook reports:

- R2 score
- Mean absolute error (MAE)
- Root mean squared error (RMSE)

## Running the Notebook

From the project folder, install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

Start Jupyter:

```bash
jupyter notebook
```

Then open `main.ipynb`.
