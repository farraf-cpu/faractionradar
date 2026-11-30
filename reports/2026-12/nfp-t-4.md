# NFP prediction — target 2026-12-04 (T-4)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-11-30T23:25:32.416987+00:00

## Final pick

**+97K jobs**

- 68% CI: [+66, +128] K · sigma source: prior (blended RMSE)
- 95% CI: [+35, +159] K
- Lean vs consensus: IN LINE WITH consensus

## Market outcome distribution (source: `kalshi-ladder`)

| Jobs count | Probability |
|------------|-------------|
| <=25K | 17.5% |
| 25-75K | 19.5% |
| 75-125K | 40.0% **(modal)** |
| 125-175K | 15.5% |
| 175-225K | 7.5% |
| 225K+ | 0.0% |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +92 K | ~55 K |
| Prediction markets (avg)  |     +92 K | ~40 K |
| ML ensemble (revised)     |     +29 K | — |
| First-print ensemble      |    +147 K | — |
| Bridge models median      |    +121 K | — |
| Sector decomposition (11) |    +121 K | — |
| Grand median (all models) |    +116 K | — |
| **Blended (Bayesian)**    | **    +97 K** | — |
