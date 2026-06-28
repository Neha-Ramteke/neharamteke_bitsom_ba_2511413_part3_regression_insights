# Residual Analysis - Part 3 Regression Insights

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Generated On:** 28-06-2026 12:10

---

## 1. Purpose of Residual Analysis

Residual analysis was performed to understand where the final regression model over-predicts or under-predicts monthly sales.

The residual is calculated as:

**Residual = Actual Monthly Sales - Predicted Monthly Sales**

A positive residual means the store performed better than the model predicted.  
A negative residual means the store performed worse than the model predicted.

---

## 2. Final Model Used

The final model used for residual analysis is:

**Multiple Regression - Sales Driver Model**

This model predicts `monthly_sales` using numerical business drivers and store type dummy variables.

---

## 3. Residual Summary

| Metric | Value |
|---|---:|
| Number of records | 320 |
| Average actual monthly sales | 680,628.72 |
| Average predicted monthly sales | 680,628.72 |
| Average residual | 0.00 |
| Average absolute residual | 32,280.55 |
| Largest positive residual | 95,347.06 |
| Largest negative residual | -129,340.66 |

---

## 4. Largest Positive Residuals

The following records had the largest positive residuals. These stores performed better than predicted by the regression model.

| Store ID | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|---|---|---|---:|---:|---:|
| STR-1030 | West | Residential | 820,519.04 | 725,171.98 | 95,347.06 |
| STR-1058 | East | High Street | 870,937.40 | 775,726.50 | 95,210.90 |
| STR-1028 | East | Mall | 713,611.16 | 624,139.17 | 89,471.99 |
| STR-1069 | West | High Street | 686,737.87 | 597,460.42 | 89,277.45 |
| STR-1027 | West | High Street | 795,153.84 | 712,151.86 | 83,001.98 |


### Business Meaning

The largest positive residual belongs to store STR-1030, where actual sales exceeded predicted sales by approximately 95,347.06.

Large positive residuals may indicate stores that are outperforming due to factors not fully captured in the model, such as better local management, stronger local demand, better merchandising, local promotions, or customer loyalty.

---

## 5. Largest Negative Residuals

The following records had the largest negative residuals. These stores performed worse than predicted by the regression model.

| Store ID | Region | Store Type | Actual Sales | Predicted Sales | Residual |
|---|---|---|---:|---:|---:|
| STR-1023 | South | Mall | 627,171.90 | 756,512.56 | -129,340.66 |
| STR-1017 | West | High Street | 685,379.08 | 796,923.29 | -111,544.21 |
| STR-1012 | West | Residential | 595,467.60 | 699,306.70 | -103,839.10 |
| STR-1007 | West | Mall | 800,451.94 | 897,290.73 | -96,838.79 |
| STR-1068 | East | Mall | 660,633.99 | 751,639.96 | -91,005.97 |


### Business Meaning

The largest negative residual belongs to store STR-1023, where actual sales were below predicted sales by approximately 129,340.66.

Large negative residuals may indicate stores where the model expected stronger sales than actually achieved. Possible reasons include operational issues, stock-outs, weak local execution, competitor impact, customer service issues, or local market conditions not included in the dataset.

---

## 6. Store Type Residual Pattern

| Store Type | Records | Average Actual Sales | Average Predicted Sales | Average Residual |
|---|---:|---:|---:|---:|
| Airport | 28 | 715,943.99 | 715,943.99 | 0.00 |
| Residential | 100 | 673,773.26 | 673,773.26 | 0.00 |
| Mall | 76 | 697,425.09 | 697,425.09 | 0.00 |
| High Street | 116 | 667,009.70 | 667,009.70 | 0.00 |


The store type with the highest average positive residual is **Airport**, suggesting the model may be under-predicting this type of store.

The store type with the lowest average residual is **High Street**, suggesting the model may be over-predicting this type of store.

---

## 7. Under-Prediction and Over-Prediction Interpretation

If a segment has consistently positive residuals, the model may be under-predicting that segment. This means the stores are achieving higher sales than expected based on the included variables.

If a segment has consistently negative residuals, the model may be over-predicting that segment. This means the stores are achieving lower sales than expected based on the included variables.

Leadership should review these stores qualitatively to identify operational or local factors that the model does not capture.

---

## 8. Limitations of Residual Analysis

1. Residuals show where the model prediction differs from actual sales, but they do not directly explain why.
2. Some residual patterns may be due to missing variables not included in the dataset.
3. Extreme residuals should be reviewed with business context before taking action.
4. Residual analysis supports diagnosis but should not be treated as proof of causation.
