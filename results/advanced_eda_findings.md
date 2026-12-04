# Advanced EDA findings — Member 2

- H1: Across 136 complete days, evening energy exceeds night energy by 62.99 Wh per reading on average. Evening is higher on 96.3% of days. The contrast is positive in 18 of 18 complete weeks.
- H2: Outdoor RH Pearson r = -0.152; Spearman r = -0.269. The full-period humidity slope changes from -1.048 to 0.236 Wh per percentage point when time controls are included. This is an association, not a causal effect.
- H3: Maximum indoor-sensor VIF = 18.10; maximum compact environmental VIF = 4.34. Compact features reduce redundancy but do not necessarily eliminate it.
- H4: The time-only model training R² is 0.153; combined training R² is 0.167. On later dates the lowest RMSE among compared models is 84.88 Wh (Humidity + time). Combined-model test R² = 0.094. Residual lag-1 correlation = 0.703.
- H5: High-minus-low outdoor temperature difference is 2.72 °C pooled and 0.44 °C with equal weighting across time-period/day-type strata. Distributions overlap and unmeasured factors remain.
- H6: Linear and quadratic temperature fits have later-date RMSEs of 91.87 and 91.48 Wh, respectively. A more flexible curve is not automatically better.

## Limitations
One residence, about 4.5 months, no direct occupancy measurements, and serially dependent observations. The models use contemporaneous weather measurements and are not validated forecasting tools. No ordinary independent-observation p-values are used. Hypotheses are exploratory, and effects are not causal.
