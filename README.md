# Neonatal Birth Weight Regression Analysis

## Repository Name

`neonatal-birth-weight-regression`

## Description

Inferential statistics and multiple linear regression in R to model neonatal birth weight from maternal, delivery, and newborn measurements.

## Overview

This project analyzes a dataset of 2,500 newborns from three hospitals. The goal is to understand which variables are associated with neonatal birth weight and to build an interpretable regression model for statistical explanation and approximate prediction.

The notebook is written in English and uses base R only, making it easy to run in a standard R environment without extra package installation.

## Project Structure

```text
.
+-- README.md
+-- neonatal_birth_weight_regression.ipynb
+-- data/
    +-- neonati.csv
```

## Analysis Questions

- What are the main descriptive patterns in birth weight, length, cranial diameter, gestational age, and maternal characteristics?
- Are there statistically significant differences in outcomes across sex, smoking status, delivery type, and hospital?
- Which predictors are most useful for modeling neonatal birth weight?
- Do regression diagnostics support practical interpretation of the selected model?
- What prediction can be made when only pregnancy count and gestational week are known?

## Methods

- Data quality checks and categorical variable encoding
- Descriptive statistics for quantitative and categorical variables
- Exploratory visualizations
- One-sample, two-sample, and chi-square inferential tests
- Multiple linear regression
- AIC-based model selection
- Residual and influence diagnostics
- Prediction interval for a limited-information scenario

## Key Takeaways

- Birth weight varies substantially across the sample.
- Gestational age and newborn body measurements are strongly related to birth weight.
- A richer regression model explains more variance, but the limited prenatal model is more appropriate when only pregnancy count and gestational age are known.
- Influential observations are expected and should be interpreted carefully because premature and very low-weight births are clinically meaningful, not automatic data errors.
- One implausible maternal age value is flagged in the notebook for transparency.

## How to Run

1. Install R.
2. Install Jupyter with an R kernel if you want to run the notebook as `.ipynb`.
3. Open `neonatal_birth_weight_regression.ipynb`.
4. Run all cells from top to bottom.

The notebook expects the dataset at:

```text
data/neonati.csv
```

## Notes

The one-sample tests use configurable reference values inside the notebook. Replace them with official population benchmarks if the project is adapted for a different context.

This project is intended for statistical learning and portfolio presentation. It is not a clinical decision tool.
