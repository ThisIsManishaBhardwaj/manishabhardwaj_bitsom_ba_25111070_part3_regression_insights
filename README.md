# Part 3 — Regression-Based Business Insights & Model Interpretation

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070

## Business Problem Summary
A retail chain's leadership wants to understand **what drives monthly store sales** so they can decide where to act — marketing spend, inventory, discounting, staffing, or prioritising certain store types/regions. This analysis uses regression to identify which factors are most strongly associated with monthly sales and translates the results into a business recommendation.

## Dataset Description
`data/business_regression_data.xlsx` — 320 store-month records across 80 stores, 14 columns. No duplicate rows. Missing values: competitor_distance_km (6) and customer_rating (8), filled with the column median for modelling. The raw file is preserved unchanged.

## Dependent and Independent Variables
- **Dependent variable:** `monthly_sales`
- **Numerical independent variables:** marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, customer_rating, holiday_flag (binary)
- **Categorical independent variables:** region (East/North/South/West), store_type (Mall/High Street/Residential/Airport)
- **Not used as predictors:** store_id and month (identifiers, not drivers); monthly_profit (an outcome, not a driver — using it would be circular).

## Regression Approach
Built in `analysis/regression_workbook.xlsx` with sheets for original data, cleaned data, dummy variables, simple regressions (live Excel SLOPE/INTERCEPT/RSQ formulas), the multiple regression output, predictions & residuals, and model comparison. Three simple regressions (footfall, staff_count, marketing_spend) and one multiple regression were run.

## Dummy Variable Approach
Categorical variables were converted to dummy (0/1) variables. To avoid the dummy-variable trap (redundancy/multicollinearity), one level of each was dropped as the reference: **store_type uses Mall as reference**, **region uses East as reference**. Each dummy coefficient is read as the sales difference versus its reference category. Full explanation in `outputs/model_equations.md`.

## Model Comparison Summary
| Model | R² | Verdict |
|-------|-----|---------|
| Simple — footfall | 0.736 | Strong single predictor |
| Simple — staff_count | 0.652 | Useful but confounded with size |
| Simple — marketing_spend | 0.167 | Weak alone |
| **Multiple (final)** | **0.857** | Best — explains ~86% of variation |

Detail in `analysis/model_comparison.md` and `outputs/regression_summary.xlsx`.

## Final Model Selected
The **multiple regression** model (R² = 0.857, Adjusted R² = 0.850). It has the highest explanatory power and isolates each driver's effect while controlling for the others.

## Business Recommendation
Focus on **footfall** and **inventory availability** (clear, significant, controllable), maintain marketing without expecting large per-rupee returns, and **stop relying on discounting** (not statistically significant, p = 0.22). Support underperforming regions (East) and store types (Residential), and review negative-residual stores operationally. Full memo in `outputs/final_recommendation.md`.

## Assumptions and Limitations
- Regression shows **association, not causation**.
- Cross-sectional data; limited time dynamics beyond a holiday flag.
- Footfall/staff/store-size likely collinear, so individual coefficients are indicative.
- Median-filled missing values slightly dampen those variables' effects.
- Omitted variables (local income, pricing, store age) are not captured.

## Screenshots Included
- `screenshots/simple_regression_output.png` — simple regression (sales vs footfall)
- `screenshots/multiple_regression_output.png` — multiple regression coefficients
- `screenshots/residuals_preview.png` — predicted values and residuals
- `screenshots/model_comparison_preview.png` — model comparison table
