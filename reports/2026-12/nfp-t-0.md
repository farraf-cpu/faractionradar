# NFP prediction — target 2026-12-04 (T-0)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-12-04T21:54:56.700078+00:00

## Final pick

**-10K jobs**

- 68% CI: [-41, +21] K · sigma source: prior (blended RMSE)
- 95% CI: [-72, +52] K
- Lean vs consensus: MODESTLY BELOW consensus

## Market outcome distribution (source: `kalshi-ladder`)

| Jobs count | Probability |
|------------|-------------|
| <=25K | 50.0% **(modal)** |
| 25-75K | 0.0% |
| 75-125K | 0.0% |
| 125-175K | 0.0% |
| 175-225K | 50.0% |
| 225K+ | 0.0% |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +92 K | ~55 K |
| Prediction markets (avg)  |     -88 K | ~40 K |
| ML ensemble (revised)     |     +34 K | — |
| First-print ensemble      |    +161 K | — |
| Bridge models median      |    +108 K | — |
| Sector decomposition (11) |    +116 K | — |
| Grand median (all models) |    +106 K | — |
| **Blended (Bayesian)**    | **    -10 K** | — |
