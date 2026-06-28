# Final Recommendation - Part 3 Regression Insights

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Repository:** neharamteke_bitsom_ba_2511413_part3_regression_insights  
**Generated On:** 28-06-2026 12:33

---

## 1. Executive Summary

Leadership wanted to understand which factors are associated with monthly sales performance across retail stores.

Regression analysis was used to study the relationship between **monthly_sales** and possible sales drivers such as marketing spend, footfall, discounting, staff count, inventory availability, competitor distance, customer rating, holiday flag and store type.

The final selected model is the **Multiple Regression - Sales Driver Model** because it provides broader business explanation than simple one-variable models.

| Model Metric | Value |
|---|---:|
| Observations | 320 |
| R-squared | 0.8470 |
| Adjusted R-squared | 0.8415 |
| RMSE | 41,310.24 |

---

## 2. Which Factors Appear Most Strongly Associated with Monthly Sales?

The following variables appear most useful based on the multiple regression model:

| Variable | Coefficient | P-value | Direction | Recommendation Meaning |
|---|---:|---:|---|---|
| footfall | 27.44 | 0.000000 | Positive | The relationship is positive and statistically useful. Footfall is associated with monthly sales. Leadership should prioritize traffic-building activities such as local promotions, store visibility and customer acquisition campaigns. |
| marketing_spend | 1.19 | 0.000000 | Positive | The relationship is positive and statistically useful. Marketing spend is associated with monthly sales. Leadership should review whether marketing allocation is being directed to stores where it produces stronger sales response. |
| inventory_availability_pct | 3,166.23 | 0.000000 | Positive | The relationship is positive and statistically useful. Inventory availability is a controllable sales driver. Leadership should focus on reducing stock-outs and improving product availability. |
| competitor_distance_km | -3,113.48 | 0.000000 | Negative | The relationship is negative and statistically useful. Competitor distance reflects local market intensity. Leadership should not treat this as a directly controllable variable but can use it for location and competitive strategy. |
| store_type_Residential | -43,397.41 | 0.000002 | Negative | The relationship is negative and statistically useful. Residential store type differs from the Airport reference category. Leadership should use this insight for store-type prioritization but avoid treating store type alone as a causal factor. |

Variables statistically useful at the 5% level:

**marketing_spend, footfall, inventory_availability_pct, competitor_distance_km, store_type_Residential, staff_count, customer_rating, store_type_High Street, holiday_flag**

Borderline useful variables:

**avg_discount_pct**

---

## 3. Variables Leadership Should Focus On

Leadership should focus more on variables that are both statistically useful and operationally meaningful.

Recommended areas of focus:

1. **Traffic and demand generation**  
   If footfall is statistically useful, stores with higher customer visits are associated with stronger sales. Leadership should improve local promotions, store visibility and campaign targeting.

2. **Marketing allocation**  
   If marketing spend is useful, marketing budgets should be reviewed store-wise and directed toward stores or regions where response is stronger.

3. **Inventory availability**  
   If inventory availability is useful, reducing stock-outs and improving product availability should be treated as a sales improvement lever.

4. **Customer experience**  
   If customer rating is useful, service quality and store experience should be improved because better ratings may support higher sales.

5. **Store type prioritization**  
   Store type dummy variables help compare High Street, Mall and Residential stores against the Airport reference category. Store-type differences can support prioritization, but they should be reviewed with local context.

---

## 4. Variables That Should Not Be Over-Interpreted

Variables with weak p-values should not be treated as strong decision drivers.

| Variable | Coefficient | P-value | Why Not Over-Interpret |
|---|---:|---:|---|
| store_type_Mall | -11,735.94 | 0.202694 | The p-value is weak, so this variable should not be used as a strong decision driver without further evidence. |

A variable can have a large coefficient but still be statistically weak. Such variables should be used only as directional signals unless supported by additional business evidence.

---

## 5. Model Comparison Summary

| Model Name | R-Squared | Adjusted R-Squared | Business Usefulness |
|---|---:|---:|---|
| Simple Regression 1 - Marketing Spend | 0.1672 | 0.1646 | Low usefulness as standalone model |
| Simple Regression 2 - Footfall | 0.7363 | 0.7355 | Strong business usefulness |
| Multiple Regression - Sales Driver Model | 0.8470 | 0.8415 | Strong business usefulness |

The multiple regression model is preferred because it includes multiple business drivers and store type dummy variables. Simple regression models are easier to understand but may give incomplete conclusions because they test one factor at a time.

---

## 6. Recommended Business Actions

Based on the regression evidence, leadership should consider the following actions:

1. **Prioritize controllable sales drivers** such as marketing spend, footfall generation, inventory availability, staffing and customer experience.
2. **Use store-level diagnostics** to identify stores that are underperforming despite favorable predictors.
3. **Review store type performance** using the dummy variable insights, especially where a store type performs differently from the Airport reference category.
4. **Avoid blanket discounting decisions** unless discount effect is statistically useful and commercially logical.
5. **Use residual analysis** to identify stores that perform much better or worse than predicted.
6. **Combine regression output with operational knowledge** before making final investment decisions.

---

## 7. Residual-Based Business Insight

Residual analysis shows where the model under-predicts or over-predicts store sales.

The model appears to under-predict **Airport** stores on average because they have the highest positive average residual of **0.00**. It appears to over-predict **High Street** stores on average because they have the lowest average residual of **0.00**.

By region, the model under-predicts **West** most on average and over-predicts **East** most on average.

Stores with large positive residuals may be doing something better than the model captures. Stores with large negative residuals may have operational issues, local market problems or execution gaps not included in the dataset.

---

## 8. Risks and Limitations

Leadership should keep the following risks in mind:

1. The model explains association, not definite cause and effect.
2. Important business variables may be missing from the dataset.
3. Coefficients can be affected by correlations between predictors.
4. Outliers were retained because extreme store performance may be valid.
5. Store-level local factors, management quality and local competition may not be fully captured.
6. Historical relationships may not remain the same in future periods.
7. Dummy variable results depend on the selected reference category.

---

## 9. Why Regression Does Not Automatically Prove Causation

Regression identifies statistical association between variables.

For example, if marketing spend is positively associated with monthly sales, it does not automatically prove that increasing marketing spend will cause sales to rise in every store. Higher-performing stores may already receive more marketing support, or both marketing spend and sales may be influenced by a third factor such as location quality or local demand.

Therefore, regression should be used as decision support. For causal proof, leadership would need stronger evidence such as controlled experiments, randomized pilots or before-after analysis with proper controls.

---

## 10. Final Recommendation

The recommended approach is to use the **multiple regression model** as the primary decision-support model.

Leadership should focus on variables that are statistically useful, operationally controllable and commercially meaningful. The strongest model-supported drivers should be prioritized for action, while statistically weak variables should not be over-interpreted.

The regression results should be combined with business judgment, store-level review and future experiments before making major budget or operational changes.

---

## 11. Supporting Files

| File | Purpose |
|---|---|
| `analysis/regression_workbook.xlsx` | Regression workbook with prepared data, dummy variables, simple regression, multiple regression and residuals |
| `analysis/model_comparison.md` | Comparison of simple and multiple regression models |
| `analysis/residual_analysis.md` | Residual analysis and business interpretation |
| `outputs/regression_summary.xlsx` | Clean comparison table of models |
| `outputs/model_equations.md` | Regression equations and dummy variable explanation |
| `outputs/final_recommendation.md` | Final business recommendation |
