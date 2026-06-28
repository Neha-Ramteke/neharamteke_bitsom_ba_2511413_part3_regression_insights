# Model Equations - Part 3 Regression Insights

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Generated On:** 28-06-2026 12:22

---

## 1. Dependent Variable

The dependent variable used in all regression models is:

**monthly_sales**

This is the business outcome leadership wants to understand and improve.

---

## 2. Simple Regression Equations

Two simple linear regression models were created. Each model uses `monthly_sales` as the dependent variable and one independent variable at a time.


### Simple Regression 1 - Marketing Spend

**Equation:**

`monthly_sales = 560,777.35 + 2.1296 × marketing_spend`

| Item | Value |
|---|---:|
| Predictor | marketing_spend |
| Coefficient | 2.1296 |
| R-squared | 0.1672 |
| P-value | 0.000000 |

**Business interpretation:**  
For every one-unit increase in `marketing_spend`, monthly sales are associated with a change of approximately **2.13**, when this variable is used alone.

**Usefulness:**  
This predictor appears statistically useful at the 5% level.


### Simple Regression 2 - Footfall

**Equation:**

`monthly_sales = 446,410.58 + 35.6780 × footfall`

| Item | Value |
|---|---:|
| Predictor | footfall |
| Coefficient | 35.6780 |
| R-squared | 0.7363 |
| P-value | 0.000000 |

**Business interpretation:**  
For every one-unit increase in `footfall`, monthly sales are associated with a change of approximately **35.68**, when this variable is used alone.

**Usefulness:**  
This predictor appears statistically useful at the 5% level.


---

## 3. Multiple Regression Equation

The final multiple regression model uses several numerical predictors and store type dummy variables.

**Equation:**

`monthly_sales = 92,457.35 + 1.1895 × marketing_spend + 27.4390 × footfall - 58,513.5433 × avg_discount_pct + 3,356.6538 × staff_count + 3,166.2349 × inventory_availability_pct - 3,113.4835 × competitor_distance_km + 12,921.2733 × holiday_flag + 12,786.7504 × customer_rating - 23,372.2647 × store_type_High Street - 11,735.9376 × store_type_Mall - 43,397.4143 × store_type_Residential`

| Model Metric | Value |
|---|---:|
| R-squared | 0.8470 |
| Adjusted R-squared | 0.8415 |
| RMSE | 41,310.24 |
| Observations | 320 |

---

## 4. Explanation of Coefficients

| Variable | Coefficient | P-value | Business Meaning |
|---|---:|---:|---|
| Intercept | 92,457.3487 | 0.045353 | Expected monthly sales when all predictors are zero. It is mainly a model baseline and should not be over-interpreted. |
| marketing_spend | 1.1895 | 0.000000 | For a one-unit increase in marketing_spend, monthly sales are associated with a change of approximately 1.19, holding other factors constant. |
| footfall | 27.4390 | 0.000000 | For a one-unit increase in footfall, monthly sales are associated with a change of approximately 27.44, holding other factors constant. |
| avg_discount_pct | -58,513.5433 | 0.089433 | For a one-unit increase in avg_discount_pct, monthly sales are associated with a change of approximately -58,513.54, holding other factors constant. |
| staff_count | 3,356.6538 | 0.005191 | For a one-unit increase in staff_count, monthly sales are associated with a change of approximately 3,356.65, holding other factors constant. |
| inventory_availability_pct | 3,166.2349 | 0.000000 | For a one-unit increase in inventory_availability_pct, monthly sales are associated with a change of approximately 3,166.23, holding other factors constant. |
| competitor_distance_km | -3,113.4835 | 0.000000 | For a one-unit increase in competitor_distance_km, monthly sales are associated with a change of approximately -3,113.48, holding other factors constant. |
| holiday_flag | 12,921.2733 | 0.040427 | For a one-unit increase in holiday_flag, monthly sales are associated with a change of approximately 12,921.27, holding other factors constant. |
| customer_rating | 12,786.7504 | 0.005204 | For a one-unit increase in customer_rating, monthly sales are associated with a change of approximately 12,786.75, holding other factors constant. |
| store_type_High Street | -23,372.2647 | 0.008191 | Compared with the reference category Airport, High Street stores are associated with a monthly sales change of approximately -23,372.26, holding other factors constant. |
| store_type_Mall | -11,735.9376 | 0.202694 | Compared with the reference category Airport, Mall stores are associated with a monthly sales change of approximately -11,735.94, holding other factors constant. |
| store_type_Residential | -43,397.4143 | 0.000002 | Compared with the reference category Airport, Residential stores are associated with a monthly sales change of approximately -43,397.41, holding other factors constant. |

---

## 5. Dummy Variable Approach

The categorical variable used for dummy variable creation is:

**store_type**

The following dummy variables were created:

1. `store_type_High Street`
2. `store_type_Mall`
3. `store_type_Residential`

The reference category is:

**Airport**

Airport was not included as a separate dummy variable in the regression model.

---

## 6. Why One Category Was Used as Reference

When using dummy variables, one category must be excluded to avoid redundancy. If all store type categories are included together with the intercept, the model will face the dummy variable trap.

In this model:

- Airport stores are the reference category.
- High Street, Mall and Residential coefficients are interpreted relative to Airport stores.
- A positive dummy coefficient means that store type is associated with higher monthly sales than Airport stores, holding other variables constant.
- A negative dummy coefficient means that store type is associated with lower monthly sales than Airport stores, holding other variables constant.

---

## 7. Statistically Useful Variables

Variables that appear statistically useful at the 5% level:

**marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Residential**

Variables that should not be over-interpreted due to weak p-values:

**avg_discount_pct, store_type_Mall**

---

## 8. Final Model Selected

**Final selected model:** Multiple Regression - Sales Driver Model

---

## 9. Reason for Selecting Final Model

The multiple regression model was selected because it provides a more complete view of monthly sales drivers compared with simple regression models.

Simple regression models are useful for understanding one relationship at a time, but monthly sales are influenced by multiple factors together. The multiple regression model includes marketing, footfall, discounting, staff, inventory, customer rating, holiday effect, competitor distance and store type.

This makes the multiple model more useful for leadership decision-making.

---

## 10. Business Interpretation

The regression model helps leadership understand which factors are associated with monthly sales performance.

Important business uses include:

1. Identifying variables most strongly associated with monthly sales.
2. Understanding whether marketing spend and footfall are useful sales drivers.
3. Evaluating whether inventory availability and customer rating matter.
4. Comparing store types after controlling for other factors.
5. Supporting decisions on marketing, staffing, inventory and store prioritization.

---

## 11. Important Caution

Regression shows association, not automatic causation.

For example, if marketing spend is positively associated with monthly sales, it does not automatically prove that increasing marketing spend will always cause sales to rise. There may be other factors, such as store location, local demand, management quality or seasonality, that also influence sales.

Therefore, regression results should be used as decision support, not as final proof of cause and effect.
