# Multiple Linear Regression – Sales Prediction

## Project Overview

This project implements **Multiple Linear Regression**, a supervised machine learning algorithm, to predict product sales based on Quantity and Discount.

The project uses the Sample Superstore dataset to train a regression model, generate sales predictions, and evaluate model performance using Python.

## Objectives

- Understand the concept of Multiple Linear Regression.
- Predict product sales using multiple independent variables.
- Analyze the relationship between Quantity, Discount, and Sales.
- Compare actual sales with predicted sales.
- Evaluate model performance using regression metrics.
- Visualize prediction results using Matplotlib.

## Dataset Information

**Dataset Name:** Sample Superstore Dataset

- Total Records: 9,994
- Total Columns: 21

### Selected Features

| Variable | Description |
|---|---|
| Quantity | Number of products ordered |
| Discount | Discount offered on products |
| Sales | Total sales amount (Target Variable) |

**Independent Variables (X):** Quantity, Discount

**Dependent Variable (Y):** Sales

## Technologies and Libraries Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Scikit-learn – Machine learning model development
- Jupyter Notebook – Code execution and analysis

## Project Workflow

1. Import the required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using `head()`, `info()`, and `describe()`.
4. Check and handle missing values.
5. Select Quantity and Discount as independent variables.
6. Select Sales as the dependent variable.
7. Split the dataset into training and testing sets (80:20).
8. Create and train the Multiple Linear Regression model.
9. Predict sales using the trained model.
10. Compare actual sales with predicted sales.
11. Evaluate the model using MAE and R² Score.
12. Visualize the results using Matplotlib.

## Model Evaluation

The model performance is evaluated using the following metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.
- **R² Score:** Measures how well the model explains variations in the target variable.

### Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 274.98 |
| R² Score | 0.0363 |

## Data Visualization

The project includes visualizations to understand the relationship between actual and predicted sales.

- **Blue Points:** Actual Sales
- **Red Line:** Predicted Sales

Matplotlib is used to represent and compare the model predictions visually.

## Project Structure

```text
Multiple-Linear-Regression/
│
├── MLR.ipynb
├── Sample - Superstore.csv
└── README.md
```

## Key Learnings

Through this project, I learned:

- Data loading and preprocessing using Pandas.
- Exploratory Data Analysis (EDA).
- Selection of independent and dependent variables.
- Training and testing of machine learning models.
- Implementation of Multiple Linear Regression.
- Model evaluation using MAE and R² Score.
- Data visualization using Matplotlib.

## Conclusion

This project demonstrates the implementation of Multiple Linear Regression for predicting product sales using Quantity and Discount from the Sample Superstore dataset.

It provided practical experience in data preprocessing, machine learning model development, prediction, performance evaluation, and visualization using Python.

## Author

**ASWINI S**
**BSC CS WITH AI**
