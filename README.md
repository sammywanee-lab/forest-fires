# Forest Fires Prevention Project

This project predicts the area burned by forest fires using weather and fire-index data, helping identify conditions that lead to larger fires.

## Dataset

The data comes from the UCI Machine Learning Repository (Forest Fires dataset). It has 517 records and 13 columns from northeast Portugal, including coordinates, month, day, temperature, humidity, wind, rain, and fire weather indices. The target variable is `area`, the hectares burned.

## Approach

1. Explored the data: summary statistics, missing values, and distributions.
2. Prepared the data by transforming the skewed target and encoding categorical features.
3. Built regression models, starting with Linear Regression.
4. Evaluated performance on a held-out test set using R-squared and RMSE.

## Key Findings

- Most fires were small, while a few very large fires dominated the total burned area.
- [ R-squared = 0.04 and RMSE = 25.3 ha.]
- [The descriptive findings are the most imporntant features for the data analysis.]
- Fire size depends on factors not recorded in the data, which limits how well any model can predict it.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, and Jupyter Notebook.

## Files

- `forest_fires_prevention_project.ipynb`: full analysis and modeling
- `forestfires.csv`: the dataset

## How to Run

1. Clone the repository.
2. Install the dependencies with pip.
3. Open the notebook in Jupyter or VS Code and run all cells.



