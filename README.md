# Negative Wholesale Electricity Prices in Germany (2020-2025)

Group 21

Members:

Megan Althoff (7648580)

Niki Likar (7671098)

Gloria Toska (7668487)

Tianqi Wang (7678787)

## Motivation

Negative wholesale electricity prices may indicate insufficient flexibility within the electricity system during periods of high generation and low demand. The increasing integration of renewable energy sources introduces fluctuations in electricity generation that do not necessarily coincide with consumption patterns (Schischke & Rathgeber, 2027).

Residual load provides a measure of the remaining electricity demand after accounting for wind and solar generation and has been shown to be correlated with wholesale electricity prices (Pavlík et al., 2025) and with the incidence of negative prices (Aust & Horsch, 2020). Thus, investigating the relationship can provide insights into changing electricity market dynamics.

Facing many changes to the energy system from 2020-2025 (e.g. nuclear exit, new curtailment rules, more storage, higher solar capacity), it needs to be tested whether the residual load threshold changes. In the past, studies have frozen historical parameters (Biber et al., 2022) or pooled years into static wind-and-solar bins (Pavlík et al., 2025), implicitly treating the relationship as stable across structural shifts. These implicit assumptions need to be evaluated. The project additionally considers structural developments in Germany's electricity system, particularly the nuclear phase-out in April 2023.

Whether the relationship has shifted matters directly for forecasting negative-price hours in a changing market. Models that assume a fixed historical relationship may distort revenue estimates for solar and battery storage investments and policymakers’ evaluations of system flexibility and market design.

### Main literature:

Aust, B.; Horsch, A. (2020): Negative market prices on power exchanges: Evidence and policy implications from Germany. The Electricity Journal, Volume 33, Issue 3, 106716, [https://doi.org/10.1016/j.tej.2020.106716](https://doi.org/10.1016/j.tej.2020.106716)

Biber, A.; Felder, M.; Wieland, C.; Spliethoff, H. (2022): Negative price spiral caused by renewables? Electricity price prediction on the German market for 2030. The Electricity Journal, Volume 35, Issue 8, [https://doi.org/10.1016/j.tej.2022.107188](https://doi.org/10.1016/j.tej.2022.107188)

Pavlík, M.; Kurimský, F.; Ševc, K. (2025): Renewable Energy and Price Stability: An Analysis of Volatility and Market Shifts in the European Electricity Sector (2015–2025). Appl. Sci. 2025, 15, 6397, [https://doi.org/10.3390/app15126397](https://doi.org/10.3390/app15126397)

Schischke, A.; Rathgeber, A. (2027): Explaining the emergence and expansion of negative electricity prices across Europe. Utilities Policy, Volume 104, Part A, 2027, 102361, [https://doi.org/10.1016/j.jup.2026.102361](https://doi.org/10.1016/j.jup.2026.102361)

## Dataset

**Title:** German Electricity Generation, Demand, and Day-Ahead Market Prices (2020–2025)

**Publisher:** Singh, Surya

**Link:** [https://data.mendeley.com/datasets/9k78fwcd2n/1](https://data.mendeley.com/datasets/9k78fwcd2n/1)

**DOI:** 10.17632/9k78fwcd2n

- **Coverage:** Germany, 01.01.2020–31.12.2025
- **Granularity:** 15-minute grid resolution
- **Size:** 210,432 observations × 32 variables
- **Target variable:** `day_ahead_price_eur_mwh` transformed into a binary variable indicating a negative price within a time unit
- **Main explanatory variables:** `residual_load_mw`, `timestamp_utc`
- **Additional variables:** Electricity demand, individual electricity generation sources, renewable energy shares, storage-related variables and cross-border electricity trading.
- **Data structure:** Electricity generation and demand are recorded at 15-minute intervals, while day-ahead prices are hourly through September 2025 and 15-minute from October 2025 onward.

## Research Question

Has the relationship between residual load and the probability of negative wholesale electricity prices in Germany changed between 2020 and 2025?

### Sub-questions

1. What hourly, weekly, monthly and yearly patterns can be observed in the occurrence of negative electricity prices?
2. To what extent can residual load account for these temporal patterns?
3. Has the residual load threshold at which negative electricity prices become likely shifted over time?
4. Does the relationship between residual load and negative electricity prices differ between the periods before and after Germany's nuclear phase-out in April 2023?

## Hypothesis

### H1 Temporal patterns

Negative electricity prices exhibit systematic temporal patterns, with higher probabilities during periods of high renewable generation and low electricity demand.

### H2 Residual load

Lower residual load is associated with a higher probability of negative wholesale electricity prices.

### H3 Temporal change

The residual load threshold at which the probability of negative electricity prices reaches 50% has changed between 2020 and 2025.

### H4 Nuclear phase-out

The relationship between residual load and the probability of negative wholesale electricity prices differs between the periods before and after Germany's nuclear phase-out.

## Variable Definitions

**Dependent variable**

A binary indicator distinguishing negative electricity prices from non-negative electricity prices:

- 1: Day-ahead electricity price below 0 EUR/MWh.
- 0: Day-ahead electricity price equal to or above 0 EUR/MWh.

**Residual load**

Total electricity demand minus electricity generation from wind and solar sources.

**Residual load threshold**

The estimated residual load level at which the predicted probability of a negative electricity price equals 50%, under specified model conditions.

**Temporal predictors**

Timestamp (continuous), as well as hour of the day, day of the week, month and year (categorical: interpretation of seasonal pattern).

**Nuclear phase-out indicator**

- 0: Before the nuclear phase-out (01.01.2020–15.04.2023).
- 1: After the nuclear phase-out (16.04.2023–31.12.2025).

## Scope of Project

The project focuses on the German day-ahead wholesale electricity market between January 2020 and December 2025.

The primary analysis investigates temporal patterns, residual load and changes in the relationship between residual load and negative electricity prices using logistic regression models. The comparison before and after the nuclear phase-out serves as an investigation of structural differences within the observation period.

Aiming to identify statistical associations using regression models, this project is not establishing any causal relationships.

**Link to our repository:** [GitHub](https://github.com/nikilikar/DataLiteracy)