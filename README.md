# DATA-467-Applied-Linear-Models
**Authors:** Vedika Agrawal, Kiernan McKeegan, & Teddy Dakos  

---

## Executive Summary & Key Findings
* **Weak standalone temperature effect:** Temperature alone explains ~2.2% of $\text{PM}_{2.5}$ variation; adding season and monitoring site raises $R^2$ to 24.6%, and a $\text{Temperature} \times \text{Season}$ interaction reaches 25.8% ($F = 15.1$, $p \approx 9 \times 10^{-10}$), jumping to 0.391 after removing 68 influential outliers.
* **Seasonality dominates:** The negative temperature association is concentrated in winter (~$-0.16\,\mu\text{g/m}^3$ per $^\circ\text{F}$), while spring and summer slopes are near zero.
* **Threshold exceedances:** Across 2,742 site-days, 384 (14.0%) exceeded the EPA "Good" limit of $9.0\,\mu\text{g/m}^3$ (31% in winter vs. 6–11% in other seasons). Phoenix's JLG Supersite exceeded the limit on ~33% of days vs. 1–3% at rural/park sites.
* **Risk curve:** In the logistic interaction model (5-fold CV AUC = 0.806), winter exceedance odds dropped by 7.7% per $^\circ\text{F}$ ($\text{OR} = 0.923$); at a typical site, winter predicted probability fell from ~40% at $45^\circ\text{F}$ to ~21% at $60^\circ\text{F}$.
* **Overdispersed counts:** Negative Binomial GLMs outperformed Poisson on exceedance counts (site-month AIC 399.3 vs. 436.9; dispersion ratios 1.97 daily and 2.22 site-month), with warmer temperatures lowering incidence rates ($\text{IRR} \approx 0.915$ daily).

---

## Data & Preprocessing
* **Sources:** EPA daily $\text{PM}_{2.5}$ (10,016 rows, 38 sites) and daily outdoor temperature (5,105 rows, 14 sites) merged on **site and date**.
* **Final cohort:** 9 co-located monitoring sites; 2,745 merged site-days, narrowed to **2,742 observations** after dropping three negative $\text{PM}_{2.5}$ readings (range $-0.80$ to $86.07\,\mu\text{g/m}^3$; overall mean $6.08\,\mu\text{g/m}^3$, SD $4.30$, median $5.40$).
* **Temperature range:** Mean $71.37^\circ\text{F}$ (SD $14.80^\circ\text{F}$), spanning $32.21^\circ\text{F}$ to $104.17^\circ\text{F}$.
* **Outcome definitions:**
  * Continuous $\text{PM}_{2.5}$ ($\mu\text{g/m}^3$), plus $\log(\text{PM}_{2.5}+1)$ and Gamma GLM sensitivity checks.
  * Binary exceedance indicator ($\text{PM}_{2.5} > 9.0\,\mu\text{g/m}^3$), with cut-off sensitivity checks at $12$, $15$, $35\,\mu\text{g/m}^3$, and top 10% ($9.9\,\mu\text{g/m}^3$).
  * Count responses: 108 site-month exceedance counts with $\log(\text{days monitored})$ offset, plus daily rounded $\text{PM}_{2.5}$ for CV RMSE comparison[cite: 4, 5, 8, 9, 10, 13, 14, 15].

---

## Modeling Framework & Comparison
| Model | Outcome Scale | AIC | BIC | 5-Fold CV (Mean) |
| :--- | :--- | :---: | :---: | :---: |
| Linear (OLS) interaction | Continuous $\text{PM}_{2.5}$ | 14,988.98 | 15,083.65 | RMSE 3.692 |
| Logistic (binomial GLM) | Binary high $\text{PM}_{2.5}$ ($>9.0\,\mu\text{g/m}^3$) | 1,749.12 | 1,843.79 | AUC 0.806 |
| Negative Binomial (count) | Daily rounded $\text{PM}_{2.5}$ | 13,225.84 | 13,308.67 | RMSE 3.682 |

*Information criteria are compared within matching likelihood frameworks rather than across outcome scales (e.g., site-month NB AIC 399.3 vs. Poisson 436.9; logistic interaction AIC 1,749.1 vs. additive 1,760.5, LR $\chi^2 = 17.34, p = 0.0006$, while BIC favored additive 1,837.4 vs. 1,843.8).*

---

##Key Visualizations
1. ANCOVA Model
![Ancova Model](https://raw.githubusercontent.com/kiernanm-apollo/DATA-467-Applied-Linear-Models/003a3f8ba7580b6b6ffc4fcfcae86f1a4745c97b/images/Ancova.png)
2. Seasonal Interactions Plot
![Ancova Model](https://raw.githubusercontent.com/kiernanm-apollo/DATA-467-Applied-Linear-Models/003a3f8ba7580b6b6ffc4fcfcae86f1a4745c97b/images/season_interaction.png)
3. GLM Plot
![Ancova Model](https://raw.githubusercontent.com/kiernanm-apollo/DATA-467-Applied-Linear-Models/003a3f8ba7580b6b6ffc4fcfcae86f1a4745c97b/images/glm.png)



* **Observational & non-random sampling:** Findings indicate association, not causation, across nine non-randomly selected monitors.
* **Serial dependence & convergence:** Daily residuals show lag-1 autocorrelation (~0.55), inflating nominal precision; the site-month NB model also flagged a non-convergence warning due to sparse rural exceedances.
* **Missing covariates:** No wind, precipitation, humidity, or wildfire smoke records were included; future work should incorporate weather covariates, expand spatial/temporal coverage, and use mixed or time-series models
