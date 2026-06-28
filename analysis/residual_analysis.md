# Residual Analysis

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070
**Model analysed:** Final multiple regression (R² = 0.857)

## Method
For every store-month record, predicted sales were computed from the final multiple-regression equation. The residual is:

`residual = actual monthly_sales − predicted_sales`

A **positive** residual means the store sold **more** than the model expected; a **negative** residual means it sold **less** than expected. Full predicted/residual values are in `analysis/regression_workbook.xlsx` (sheet `6_Predictions_Residuals`).

## Top 5 Largest Positive Residuals (sold MORE than predicted)
| store_id | month | store_type | region | actual | predicted | residual |
|----------|-------|------------|--------|--------|-----------|----------|
| STR-1058 | 2025-02-01 | High Street | East | 870,937 | 759,920 | 111,017 |
| STR-1028 | 2025-04-01 | Mall | East | 713,611 | 610,532 | 103,079 |
| STR-1073 | 2025-03-01 | Residential | East | 813,317 | 721,416 | 91,901 |
| STR-1051 | 2025-02-01 | Airport | East | 787,716 | 701,381 | 86,334 |
| STR-1026 | 2025-04-01 | Mall | East | 625,514 | 540,235 | 85,279 |

## Top 5 Largest Negative Residuals (sold LESS than predicted)
| store_id | month | store_type | region | actual | predicted | residual |
|----------|-------|------------|--------|--------|-----------|----------|
| STR-1023 | 2025-02-01 | Mall | South | 627,172 | 764,039 | -136,867 |
| STR-1017 | 2025-03-01 | High Street | West | 685,379 | 805,280 | -119,901 |
| STR-1012 | 2025-01-01 | Residential | West | 595,468 | 709,914 | -114,446 |
| STR-1007 | 2025-02-01 | Mall | West | 800,452 | 912,345 | -111,893 |
| STR-1060 | 2025-01-01 | Mall | West | 721,079 | 808,022 | -86,942 |

## What These Residuals Mean in Business Terms
- **Large positive residuals** are stores that outperform what their footfall, staffing, marketing, inventory, type, and region would predict. They may have a strong local manager, a loyal customer base, an unusually favourable location, or a one-off event the model can't see. These are worth studying as **best-practice cases** — what are they doing that others aren't?
- **Large negative residuals** are stores that underperform their profile. Despite comparable inputs, they sell less than expected — possibly due to operational issues, local competition not captured by distance alone, staffing quality, or data quirks. These are **diagnostic candidates** for a closer operational review.

## Under- or Over-prediction by Store Type
Because the model already includes store_type dummies, the average residual within each store type is essentially zero — the model is **not systematically biased** for or against any single store type on average. That is a good sign: the structural differences between Mall, High Street, Residential, and Airport stores are already absorbed by the dummy variables, so the remaining residuals reflect store-specific performance rather than a whole category being mis-modelled.

The practical implication is that residuals should be read **store by store**, not "all Residential stores are under-predicted." The outliers above are individual stores to investigate, not evidence that the model fails for an entire category.

## Limitations of the Residual View
Residuals capture only what the model's variables miss. A large residual is a signal to investigate, not a verdict — the cause could be a genuine performance difference, an omitted variable (e.g. local income), or simple month-to-month noise.
