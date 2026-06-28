# Model Equations

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070
**Dependent variable:** monthly_sales (currency)

## Simple Regression Equations
1. **Sales ~ Footfall**
   `monthly_sales = 446,410.58 + 35.68 × footfall`
   Each additional monthly visitor is associated with ~₹35.7 more in monthly sales. R² = 0.736.

2. **Sales ~ Staff count**
   `monthly_sales = 400,551.47 + 16,984.03 × staff_count`
   Each additional staff member is associated with ~₹16,984 more in monthly sales. R² = 0.652.

3. **Sales ~ Marketing spend**
   `monthly_sales = 560,777.35 + 2.13 × marketing_spend`
   Each extra ₹1 of marketing spend is associated with ~₹2.13 more in sales, but this predictor alone explains little (R² = 0.167).

## Multiple Regression Equation (Final Model)
```
monthly_sales = 74,456.90
  + 1.21 × marketing_spend
  + 27.34 × footfall
  − 41,243.15 × avg_discount_pct
  + 3,508.40 × staff_count
  + 3,062.21 × inventory_availability_pct
  − 3,438.11 × competitor_distance_km
  + 15,157.29 × holiday_flag
  + 12,509.46 × customer_rating
  + 11,862.24 × (store_type = Airport)
  − 12,613.59 × (store_type = High Street)
  − 32,832.85 × (store_type = Residential)
  + 9,948.71 × (region = North)
  + 21,089.57 × (region = South)
  + 25,291.42 × (region = West)
```
R² = 0.857, Adjusted R² = 0.850.

## Explanation of Each Coefficient (business language)
- **Intercept (74,457):** baseline sales for a reference store (Mall, East region) with all numeric drivers at zero — not directly meaningful on its own, just the anchor of the equation.
- **footfall (+27.3):** the single strongest driver — more visitors strongly lift sales.
- **marketing_spend (+1.21):** positive and significant, but each marketing rupee returns only ~₹1.2 in sales within the model — a modest lever.
- **staff_count (+3,508):** more staff is linked to higher sales (better service/coverage), significant.
- **inventory_availability_pct (+3,062):** higher product availability lifts sales — a clear operational lever.
- **competitor_distance_km (−3,438):** the further the nearest competitor, the *lower* the sales here, likely because distant competitors correspond to lower-density/lower-traffic locations rather than competition helping — interpret with care.
- **holiday_flag (+15,157):** holiday periods add sales, as expected.
- **customer_rating (+12,509):** better-rated stores sell more.
- **avg_discount_pct (−41,243):** negative but **not statistically significant (p = 0.22)** — discounting does not clearly drive sales in this data and should not be over-interpreted.

## Dummy Variables & Reference Categories
- **store_type** has four levels: Mall, High Street, Residential, Airport. We created three dummy variables (Airport, High Street, Residential) and used **Mall as the reference category**. Each coefficient is the sales difference versus a Mall store. Residential stores sell ~₹32,833 less than comparable Mall stores; High Street ~₹12,614 less; Airport ~₹11,862 more (not significant).
- **region** has four levels: East, North, South, West. We created three dummies (North, South, West) with **East as the reference category**. South (+21,090) and West (+25,291) sell significantly more than East; North is not significantly different.
- **Why drop one category:** including all categories plus an intercept creates perfect redundancy (the "dummy variable trap" / multicollinearity). Dropping one level per categorical variable as the reference avoids this and lets every other level be read as a difference from the reference.

## Final Model Selected
**The multiple regression model (M4).**

**Reason:** it has the highest explanatory power (R² = 0.857 vs 0.736 for the best simple model), it isolates the effect of each driver while holding the others constant, and it surfaces which levers are genuinely significant (footfall, staff, inventory, marketing, holiday, rating, store type, region) versus weak (discount). A simple model would credit one variable with effects that actually belong to others.
