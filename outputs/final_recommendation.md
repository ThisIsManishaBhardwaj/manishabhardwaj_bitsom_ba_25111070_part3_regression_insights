# Final Recommendation

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070
**To:** Retail leadership team
**Re:** What drives monthly store sales, and where to focus

## Which Factors Are Most Strongly Associated with Monthly Sales?
Based on the final multiple regression (R² = 0.857), the strongest, statistically significant drivers are:
1. **Footfall** — by far the largest driver; more visitors strongly lift sales.
2. **Staffing** — more staff is linked to higher sales (service/coverage).
3. **Inventory availability** — better product availability raises sales (operational lever).
4. **Customer rating** and **holiday periods** — both add meaningfully to sales.
5. **Marketing spend** — positive and significant, but a small per-rupee effect.
6. **Store type and region** — South and West regions, and Mall/Airport store types, sell more than the East/Residential baselines.

## Which Variables Should Leadership Focus On?
- **Footfall** — invest in whatever reliably increases visits (location, local awareness, in-mall positioning).
- **Inventory availability** — a controllable operational lever with a clear, significant positive effect; reducing stockouts is low-risk and high-return.
- **Staffing** — adequate staffing supports sales, though it overlaps with store size, so scale it sensibly.
- **Underperforming regions/store types** (East region, Residential stores) — targeted support given their structural gap.

## Which Variables Should NOT Be Over-interpreted?
- **avg_discount_pct** — negative coefficient but **not statistically significant (p = 0.22)**. The data does **not** support discounting as a sales driver; do not build a discounting strategy on this.
- **competitor_distance_km** — its negative sign is counter-intuitive (further competitors → lower sales) and likely reflects location/density rather than competition itself; treat as a control, not an action lever.
- **Intercept** — a mathematical anchor, not a real "baseline sales" figure.

## Recommended Business Action
1. Prioritise **footfall-generating** investments and **inventory availability** improvements — the two clearest, most defensible levers.
2. Maintain marketing spend but **do not expect large returns per rupee**; test marketing changes rather than assuming impact.
3. **Pause aggressive discounting** as a sales tactic — it shows no significant association with higher sales and may erode margin.
4. Run an **operational review of negative-residual stores** (see `analysis/residual_analysis.md`) and study positive-residual stores for replicable best practices.

## Risks and Limitations
- **Cross-sectional data:** a snapshot of store-months; no trend/seasonality modelling beyond the holiday flag.
- **Multicollinearity:** footfall, staffing, and store size move together, so individual coefficients should be read as indicative, not exact.
- **Omitted variables:** local income, pricing, store age, and staff quality are not in the data.
- **Some missing values** (competitor_distance_km, customer_rating) were filled with medians, which slightly dampens those variables' effects.

## Why Regression Shows Association, Not Causation
Regression measures how variables **move together**, holding others constant — it does not prove that changing one variable will *cause* sales to change. For example, high-footfall stores sell more, but footfall may itself be driven by good locations or strong brands; simply trying to inflate footfall elsewhere may not yield the same sales lift. Establishing causation would require controlled experiments (like the A/B test in Part 2) or natural experiments, not observational regression alone. Leadership should treat these results as **strong evidence of where to look and test**, not as guaranteed cause-and-effect levers.
