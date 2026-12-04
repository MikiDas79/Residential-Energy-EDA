# Primary EDA findings — handover to Member 2

Dataset: 19,735 observations, 38 columns. All energy readings retained.

- Q1: Peak mean hour 18:00 (190.36 Wh); lowest 03:00 (48.24 Wh). Weekend mean 100.58 Wh versus weekday 96.59 Wh.
- Q2: Outdoor temperature r = 0.099; outdoor RH r = -0.152. Other weather correlations are weak.
- Q3: Strongest marginal environmental association: rh_out, r = -0.152. Sensor correlations suggest redundancy.
- Q4: High group accounts for 26.4% of readings and 57.4% of energy. Overall median 60 Wh, mean 97.69 Wh.
- Q5: Average indoor temperature r = 0.055; average indoor RH r = -0.020. Local sensors may differ.

## Candidate investigations for Notebook 03
1. Compare time-period energy distributions within weekday and weekend groups; assess daily-level differences and temporal dependence.
2. Compare Pearson and Spearman relationships for outdoor RH and temperature; investigate whether associations persist within time periods or after adjusting for time.
3. Examine multicollinearity among temperature sensors before selecting regression features; avoid including an average together with all its component sensors.
4. Explore simple and multiple regression as descriptive tools, inspect residuals and consider nonlinear patterns if justified. Do not use energy level, rolling energy or outlier flag as independent predictors of appliances.
5. Compare high- and low-use environmental conditions within similar time periods; report overlap and uncertainty, not causal claims.

Limitations: one residence, limited months, no direct occupancy information, repeated time observations. Formal tests are optional and must respect assumptions.
