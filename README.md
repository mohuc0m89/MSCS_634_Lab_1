# MSCS_634_Lab_1

## Purpose
This lab demonstrates data visualization, data preprocessing, and statistical analysis using Jupyter Notebook and a retail sales dataset.

## Files Included
- `MSCS_634_Lab_1.ipynb` - Jupyter Notebook for the lab
- `retail_sales_dataset.csv` - Dataset used in the notebook

## Key Insights
- Revenue tends to rise with higher ad spend, suggesting a positive relationship.
- Revenue varies across product categories, showing differences in performance.
- Missing values were handled using mean replacement for numeric columns.
- Outliers in revenue were detected using the IQR method and removed.
- Data reduction, scaling, and discretization were applied to prepare the data for analysis.
- Statistical analysis provided summary measures and correlations among numerical features.

## Challenges / Decisions
- A synthetic dataset was created so the notebook remains self-contained and easy to run.
- Mean replacement was used for missing numeric values because it is simple and appropriate for this lab.
- IQR was chosen for outlier detection because it is clear and commonly used in data preprocessing exercises.
