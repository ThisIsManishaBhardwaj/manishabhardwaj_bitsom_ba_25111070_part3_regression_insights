# Model Comparison

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070

| Model | Variables Used | R-squared | Significant Variables | Business Usefulness | Limitations |
|-------|----------------|-----------|-----------------------|---------------------|-------------|
| **M1 — Simple: Footfall** | DV: monthly_sales; IV: footfall | 0.736 | footfall (p < 0.001) | High — footfall alone explains ~74% of sales variation | Ignores marketing, staffing, store type, region; credits footfall with effects of other factors |
| **M2 — Simple: Staff count** | DV: monthly_sales; IV: staff_count | 0.652 | staff_count (p < 0.001) | Medium — useful signal | Staff count is partly a proxy for store size/footfall; confounded |
| **M3 — Simple: Marketing spend** | DV: monthly_sales; IV: marketing_spend | 0.167 | marketing_spend (p < 0.001) | Low alone | Explains little variance by itself; marketing effect is small once other drivers are controlled |
| **M4 — Multiple (FINAL)** | DV: monthly_sales; IVs: marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating + store_type dummies (ref Mall) + region dummies (ref East) | 0.857 | footfall, marketing_spend, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, store_type (High Street, Residential), region (South, West) | High — explains ~86% of variation and separates each driver's effect | Association not causation; possible multicollinearity (footfall/staff); cross-sectional snapshot; avg_discount_pct not significant |

## Discussion
The simple models each tell a partial story. Footfall (M1) is the strongest single predictor, and staff count (M2) is close behind — but staff count is partly a stand-in for store size, so its simple-model strength is somewhat borrowed. Marketing spend (M3) looks weak on its own.

The multiple regression (M4) is clearly the best model: it lifts explanatory power to **R² = 0.857** and, crucially, lets us read each driver's effect while holding the others constant. It confirms footfall and staffing as real drivers, shows marketing has a small but significant effect, identifies operational levers (inventory availability), and reveals structural differences by store type and region. It also shows that **discounting is not a significant driver** — something none of the simple models could establish.

## What the Models Do Not Capture
- **Causation:** regression shows association, not proof of cause. High footfall correlates with sales, but we cannot conclude that artificially boosting footfall would raise sales by the same amount.
- **Multicollinearity:** footfall, staff count, and store size likely move together, which can make individual coefficients less stable.
- **Time dynamics:** this is a cross-section of store-months; it does not model trends, seasonality beyond the holiday flag, or lagged effects.
- **Omitted variables:** factors like local income, pricing, or store age are not in the data and could influence sales.
