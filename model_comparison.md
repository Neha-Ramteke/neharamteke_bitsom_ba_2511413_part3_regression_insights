# Model Comparison - Part 3 Regression Insights

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Generated On:** 28-06-2026 12:00

---

## 1. Purpose of Model Comparison

The purpose of this comparison is to evaluate whether simple regression models or the multiple regression model provide better business insight into monthly sales performance across stores.

The dependent variable in all models is:

**monthly_sales**

---

## 2. Models Compared

| Model Name | Variables Used | R-Squared | Adjusted R-Squared | Significant Variables | Business Usefulness | Limitations |
|---|---|---:|---:|---|---|---|
| Simple Regression 1 - Marketing Spend | marketing_spend | 0.1672 | 0.1646 | marketing_spend | Low usefulness as standalone model | Uses only one predictor, so it may miss other important sales drivers. |
| Simple Regression 2 - Footfall | footfall | 0.7363 | 0.7355 | footfall | Strong business usefulness | Uses only one predictor, so it may miss other important sales drivers. |
| Multiple Regression - Sales Driver Model | marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Mall, store_type_Residential | 0.8470 | 0.8415 | marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Residential | Strong business usefulness | Explains association, not causation. Some variables may be correlated with each other or influenced by unobserved store conditions. |

---

## 3. Interpretation of R-Squared

R-squared measures how much variation in monthly sales is explained by the model.

A higher R-squared means the model explains more of the observed variation in sales. However, a model should not be selected only because it has a higher R-squared. Business usefulness, interpretability, p-values and model limitations must also be considered.

---

## 4. Simple Regression Interpretation

The simple regression models are useful for understanding the individual relationship between one predictor and monthly sales.

However, they are limited because each model considers only one factor at a time. Store sales are usually influenced by multiple factors such as marketing spend, footfall, inventory availability, discounting, staff availability, customer rating and store type.

---

## 5. Multiple Regression Interpretation

The multiple regression model is more useful for leadership decision-making because it evaluates several sales drivers together.

It includes numerical predictors and store type dummy variables. This allows the model to estimate the association of each predictor with monthly sales while holding other included variables constant.

---

## 6. Final Model Selected

**Final selected model:** Multiple Regression - Sales Driver Model

### Reason for selection

The selected model provides the best balance of explanatory power and business usefulness. It includes multiple drivers of sales performance and gives leadership a more complete view than simple one-variable models.

---

## 7. Significant Variables

The variables with useful p-values in the multiple regression model are:

**marketing_spend, footfall, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type_High Street, store_type_Residential**

Variables with weak p-values should not be over-interpreted, even if their coefficients appear large.

---

## 8. Business Usefulness

The final model can help leadership understand which factors are most strongly associated with monthly sales. It can support decisions around marketing spend, inventory availability, staffing, discounting and store-type prioritization.

---

## 9. Limitations

1. Regression shows association, not automatic causation.
2. Important variables may be missing from the dataset.
3. Some predictors may be correlated with each other.
4. Store-level business context may affect sales but may not be fully captured.
5. The model is based on historical data and may not predict future performance perfectly.
