# Difference-in-Differences

Exploring Difference-in-Differences (DiD) estimation methods using synthetic panel data — comparing classic and modern approaches for causal inference under staggered treatment adoption.

## Overview

This project walks through DiD from the ground up: starting with the classic 2×2 design, then surfacing how Two-Way Fixed Effects breaks down under staggered adoption, and applying modern estimators that fix the problem. Sensitivity analysis quantifies how robust the findings are to violations of parallel trends.

**Methods explored:**

- Classic 2×2 DiD and event study (`MultiPeriodDiD`)
- Bacon Decomposition — exposing TWFE's "forbidden comparisons"
- Callaway-Sant'Anna — doubly robust estimator for staggered designs
- HonestDiD — sensitivity analysis for parallel trends violations

## Key Results

| Method | Estimate | True Effect | Note |
|---|---|---|---|
| Classic 2×2 DiD | 5.12 | 5.0 | 95% CI: [4.64, 5.60] |
| TWFE (staggered) | 2.18 | — | Biased — 28.3% weight on forbidden comparisons |
| Callaway-Sant'Anna | 2.41 | — | 10% correction over TWFE |

## Findings

**Classic DiD recovers the true effect.** With a single treatment onset, the 2×2 estimator closely estimated the true ATT of 5.0 (estimate: 5.12, p < 0.001). Pre-treatment trends between treated and control groups were statistically indistinguishable (p = 0.29), supporting the parallel trends assumption.

![DiD Treatment Effect](did_treatment_effect.png)

**TWFE is biased under staggered adoption.** The Bacon decomposition revealed that 28.3% of TWFE's weight came from "forbidden" comparisons — using already-treated units as controls. These comparisons produced lower estimates (avg 1.60) than clean treated-vs-never-treated comparisons (avg 2.37), dragging the overall TWFE estimate downward.

![Bacon Decomposition](did_bacon_decomposition.png)

**The treatment effect is robust to parallel trends violations.** HonestDiD sensitivity analysis showed the ATT remains statistically significant up to M = 4.0, meaning parallel trends would need to be violated by more than 4× the worst pre-treatment departure before the conclusion changes. The confidence interval only includes zero at M = 5.0.

![HonestDiD Sensitivity](did_honest_sensitivity.png)

## Requirements

```
numpy
pandas
matplotlib
diff-diff
```

## References

- Callaway & Sant'Anna (2021). *Journal of Econometrics*
- Goodman-Bacon (2021). *Journal of Econometrics*
- Rambachan & Roth (2023). *Review of Economic Studies*
- Cunningham (2021). *Causal Inference: The Mixtape*
