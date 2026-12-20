# Machine Learning Assignments & House Price Prediction

This repository contains my Machine Learning assignments and mini project using Python and Scikit-learn. It covers regression and classification algorithms with real-world datasets.

## Projects Included

### 1. Linear Regression – California Housing Dataset
- Loads the California Housing dataset.
- Splits the dataset into training and testing sets.
- Trains a Linear Regression model.
- Evaluates performance using R², Mean Absolute Error (MAE), and Mean Squared Error (MSE).
- Plots actual vs. predicted house prices.

**File:** `01_linear_regression_housing.py`

### 2. Logistic Regression – Titanic Dataset
- Loads the Titanic dataset.
- Handles missing values.
- Converts categorical features into numerical values.
- Scales the input features.
- Trains a Logistic Regression model to predict passenger survival.
- Evaluates performance using accuracy, classification report, and confusion matrix.

**File:** `02_logistic_regression_titanic.py`

### 3. House Price Prediction – Mini Project
- Uses the Kaggle House Prices dataset.
- Selects relevant numerical features.
- Handles missing values.
- Trains a Linear Regression model to predict house prices.
- Evaluates performance using R², MAE, MSE, and RMSE.
- Generates actual vs. predicted price visualizations.

**File:** `03_house_price_prediction_project.py`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run

Run the assignments individually:

```bash
python 01_linear_regression_housing.py
```

```bash
python 02_logistic_regression_titanic.py
```

For the House Price Prediction project:

1. Download the dataset from [Kaggle – House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data).
2. Extract the downloaded files.
3. Place `train.csv` in the same directory as the project Python file.
4. Run:

```bash
python 03_house_price_prediction_project.py
```

## Repository Structure

```text
Machine-Learning/
│
├── 01_linear_regression_housing.py
├── 02_logistic_regression_titanic.py
├── 03_house_price_prediction_project.py
├── README.md
│
└── Generated Files/
    ├── housing_predictions.csv
    ├── housing_actual_vs_predicted.png
    ├── titanic_confusion_matrix.png
    ├── house_price_predictions.csv
    └── house_price_actual_vs_predicted.png
```

*Generated files will appear after running the corresponding scripts.*

## Learning Outcomes

- Understanding supervised machine learning.
- Implementing Linear Regression and Logistic Regression.
- Preparing and preprocessing datasets.
- Splitting data into training and testing sets.
- Evaluating machine learning models.
- Visualizing model predictions.

## Author

**Your Name**

Machine Learning Assignments and Mini Project
