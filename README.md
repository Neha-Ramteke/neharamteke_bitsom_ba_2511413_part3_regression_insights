# Part 3: Regression-Based Business Insights & Model Interpretation

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Course:** Business Analytics with Gen & Agentic AI  
**Repository Name:** neharamteke_bitsom_ba_2511413_part3_regression_insights  

---

## 1. Business Problem Summary

This project analyzes monthly sales performance across retail stores using regression analysis.

The leadership team wants to understand which factors are associated with monthly sales so that they can make better decisions about marketing spend, inventory availability, discounting strategy, staffing, store-type prioritization and regional business actions.

The key business question is:

**Which factors appear most strongly associated with monthly sales performance across stores?**

---

## 2. Dataset Description

The dataset used is:

`data/business_regression_data.xlsx`

The main sheet contains store-level monthly performance data.

| Item | Description |
|---|---|
| Prepared records | 320 |
| Unique stores | 80 |
| Dependent variable | monthly_sales |
| Main analysis file | analysis/regression_workbook.xlsx |

The original dataset was preserved in the `data/` folder. The cleaned and prepared dataset was created separately inside the regression workbook.

---

## 3. Required Folder Structure

```text
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```

---

## 4. Dependent and Independent Variables

### Dependent Variable

The dependent variable is:

**monthly_sales**

This is the business outcome that leadership wants to explain.

### Potential Independent Variables

The following variables were reviewed as possible sales drivers:

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- region
- store_type

### Numerical Variables

Numerical variables used or reviewed for regression include:

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- monthly_sales

### Categorical Variables

Categorical variables reviewed include:

- region
- store_type

### Variables Not Used Directly

- store_id: identifier only
- month: time variable, not used directly in the core regression model
- monthly_profit: separate business outcome, not used as a sales driver

---

## 5. Regression Approach

The analysis followed these steps:

1. Reviewed dataset structure and data dictionary.
2. Identified dependent and independent variables.
3. Cleaned and prepared the dataset.
4. Created dummy variables for store type.
5. Ran two simple regression models.
6. Ran one multiple regression model.
7. Compared models using R-squared, adjusted R-squared, p-values and business usefulness.
8. Calculated predicted sales and residuals for the selected final model.
9. Prepared business interpretation and final recommendation.

---

## 6. Dummy Variable Approach

Dummy variables were created for the categorical variable:

**store_type**

The dummy variables created were:

- store_type_High Street
- store_type_Mall
- store_type_Residential

The reference category used was:

**Airport**

Airport was excluded from the regression equation to avoid the dummy variable trap. The coefficients of High Street, Mall and Residential store types are interpreted relative to Airport stores.

The detailed explanation is available in:

`outputs/model_equations.md`

---

## 7. Simple Regression Models

Two simple regression models were created:

1. `monthly_sales ~ marketing_spend`
2. `monthly_sales ~ footfall`

Simple regression is useful for understanding one relationship at a time. However, it is limited because monthly sales are usually influenced by many factors together.

A screenshot of the simple regression outputs is available in:

`screenshots/simple_regression_output.png`

---

## 8. Multiple Regression Model

The multiple regression model included numerical predictors and store type dummy variables.

The selected final model is:

**Multiple Regression - Sales Driver Model**

| Model Metric | Value |
|---|---:|
| Observations | 320 |
| R-squared | 0.8470 |
| Adjusted R-squared | 0.8415 |
| RMSE | 41,310.24 |

A screenshot of the multiple regression output is available in:

`screenshots/multiple_regression_output.png`

---

## 9. Model Comparison Summary

| Model Name | Variables Used | R-Squared | Adjusted R-Squared | Business Usefulness |
|---|---|---:|---:|---|
| Simple Regression 1 - Marketing Spend | marketing_spend | 0.1672 | 0.1646 | Low usefulness as standalone model |
| Simple Regression 2 - Footfall | footfall | 0.7363 | 0.7355 | Strong business usefulness |
| Multiple Regression - Sales Driver Model | marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Mall, store_type_Residential | 0.8470 | 0.8415 | Strong business usefulness |

The multiple regression model was selected as the final model because it provides broader business explanation than simple one-variable models.

The detailed model comparison is available in:

`analysis/model_comparison.md`

The clean model comparison table is available in:

`outputs/regression_summary.xlsx`

---

## 10. Important Regression Insights

Variables that appear statistically useful at the 5% level:

**marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Residential**

Variables that should not be over-interpreted due to weak p-values:

**avg_discount_pct, store_type_Mall**

Top model-supported predictors:

| Variable | Coefficient | P-value | Direction | Business Meaning |
|---|---:|---:|---|---|
| footfall | 27.44 | 0.000000 | Positive | For a one-unit increase in footfall, monthly sales are associated with a change of approximately 27.44, holding other factors constant. |
| marketing_spend | 1.19 | 0.000000 | Positive | For a one-unit increase in marketing_spend, monthly sales are associated with a change of approximately 1.19, holding other factors constant. |
| inventory_availability_pct | 3,166.23 | 0.000000 | Positive | For a one-unit increase in inventory_availability_pct, monthly sales are associated with a change of approximately 3,166.23, holding other factors constant. |
| competitor_distance_km | -3,113.48 | 0.000000 | Negative | For a one-unit increase in competitor_distance_km, monthly sales are associated with a change of approximately -3,113.48, holding other factors constant. |
| store_type_Residential | -43,397.41 | 0.000002 | Negative | Compared with the reference category Airport, Residential stores are associated with a monthly sales change of approximately -43,397.41, holding other factors constant. |
| staff_count | 3,356.65 | 0.005191 | Positive | For a one-unit increase in staff_count, monthly sales are associated with a change of approximately 3,356.65, holding other factors constant. |

---

## 11. Correlation Preview

Before regression, correlation with monthly sales was reviewed as an initial directional check.

| Independent Variable | Correlation with Monthly Sales |
|---|---:|
| footfall | 0.8581 |
| staff_count | 0.8076 |
| marketing_spend | 0.4090 |
| holiday_flag | 0.1953 |
| inventory_availability_pct | 0.1145 |
| customer_rating | -0.0264 |

Correlation is only an initial association measure. Regression was used for deeper interpretation.

---

## 12. Residual Analysis Summary

Predicted sales and residuals were calculated for the final multiple regression model.

Residual formula:

**Residual = Actual Monthly Sales - Predicted Monthly Sales**

A positive residual means the store performed better than predicted.  
A negative residual means the store performed worse than predicted.

The residual analysis suggests that the model under-predicts **Airport** stores on average and over-predicts **High Street** stores on average.

The detailed residual analysis is available in:

`analysis/residual_analysis.md`

The residual screenshot is available in:

`screenshots/residuals_preview.png`

---

## 13. Final Business Recommendation

The final recommendation is to use the multiple regression model as a decision-support tool for identifying store sales drivers.

Leadership should focus on variables that are:

1. Statistically useful
2. Operationally controllable
3. Commercially meaningful

Recommended business actions include:

- Improve customer traffic and footfall generation.
- Review marketing spend allocation across stores.
- Improve inventory availability and reduce stock-outs.
- Use customer rating insights to improve store experience.
- Review store-type performance using dummy variable interpretation.
- Use residual analysis to identify stores performing much better or worse than predicted.

The detailed recommendation is available in:

`outputs/final_recommendation.md`

---

## 14. Assumptions

1. monthly_sales is the correct dependent variable.
2. The relationship between predictors and monthly sales is treated as approximately linear.
3. Missing numeric values were handled using median imputation where required.
4. Outliers were flagged but retained because extreme store performance may be valid.
5. Airport was used as the reference category for store type dummy variables.
6. P-values below 0.05 were treated as statistically useful.
7. Regression results are interpreted as association, not proof of causation.

---

## 15. Limitations

1. Regression does not automatically prove causation.
2. Important factors such as store manager quality, local events and competitor promotions may be missing.
3. Some predictors may be correlated with each other.
4. Historical relationships may not remain unchanged in the future.
5. Residuals show prediction gaps but do not directly explain why they occur.
6. Store-type coefficients depend on the selected reference category.
7. Business decisions should combine regression evidence with operational judgment.

---

## 16. Output Files

| File | Purpose |
|---|---|
| `data/business_regression_data.xlsx` | Original dataset |
| `analysis/regression_workbook.xlsx` | Prepared data, dummy variables, regression outputs and residuals |
| `analysis/model_comparison.md` | Model comparison explanation |
| `analysis/residual_analysis.md` | Residual analysis and business interpretation |
| `outputs/regression_summary.xlsx` | Clean model comparison workbook |
| `outputs/model_equations.md` | Regression equations and dummy variable explanation |
| `outputs/final_recommendation.md` | Final business recommendation |
| `README.md` | Project documentation |

---

## 17. Screenshots Included

| Screenshot | Description |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression output |
| `screenshots/multiple_regression_output.png` | Multiple regression output |
| `screenshots/residuals_preview.png` | Predicted values and residuals |
| `screenshots/model_comparison_preview.png` | Model comparison table |

---

## 18. Final Submission Checklist

- Repository name follows the required naming rule.
- Required folder structure is followed.
- Dataset is placed in the correct folder.
- Regression workbook is complete.
- Dummy variables are created and explained.
- Simple regression models are included.
- Multiple regression model is included.
- Residual analysis is included.
- Final recommendation is included.
- README is complete.
- Required screenshots are included.
- Repository should be public or evaluator-accessible.
