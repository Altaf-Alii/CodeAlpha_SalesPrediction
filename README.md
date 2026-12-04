# CodeAlpha_SalesPrediction

## Overview
This project predicts product sales based on advertising spend on TV, Radio and Newspaper, and analyzes how each platform affects sales. It was completed as part of the CodeAlpha Data Science Internship (Task 4).

## Dataset
The Advertising dataset (200 samples) with three features (TV, Radio, Newspaper advertising spend) and the target variable Sales.

## Workflow
1. Data loading and exploration
2. Data cleaning (removing the index column)
3. Data visualization (sales distribution, correlation heatmap, scatter plots)
4. Train/test split (80/20) and feature scaling
5. Training and comparing three models: Linear Regression, Random Forest, Gradient Boosting
6. Evaluation using MAE, RMSE and R2 score
7. Analysis of advertising impact (feature importance and regression coefficients)
8. Predicting sales for new advertising budgets

## Key Insights
- TV advertising has the strongest relationship with sales.
- Radio advertising has a smaller but meaningful effect.
- Newspaper advertising has almost no effect on sales.
- Marketing budget is best focused on TV and Radio.

## Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Clone this repository:
   ```
   git clone https://github.com/Altaf-Alii/CodeAlpha_SalesPrediction.git
   ```
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open `sales_prediction.ipynb` in VS Code or Jupyter Notebook and run all cells.

## Results
The best model was Gradient Boosting with an R2 score of 0.9831 and a mean absolute error of 0.6181 on the test set.

## Author
Altaf Ali