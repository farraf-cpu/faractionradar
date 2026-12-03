# NFP prediction — target 2026-12-04 (T-1)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-12-03T12:38:27.223109+00:00

## Final pick

**+104K jobs**

- 68% CI: [+73, +135] K · sigma source: prior (blended RMSE)
- 95% CI: [+42, +165] K
- Lean vs consensus: SLIGHTLY ABOVE consensus

## Market outcome distribution (source: `kalshi-ladder`)

| Jobs count | Probability |
|------------|-------------|
| <=25K | 17.5% |
| 25-75K | 19.5% |
| 75-125K | 39.0% **(modal)** |
| 125-175K | 15.5% |
| 175-225K | 8.5% |
| 225K+ | 0.0% |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +92 K | ~55 K |
| Prediction markets (avg)  |    +100 K | ~40 K |
| ML ensemble (revised)     |     +15 K | — |
| First-print ensemble      |    +172 K | — |
| Bridge models median      |    +122 K | — |
| Sector decomposition (11) |    +121 K | — |
| Grand median (all models) |    +119 K | — |
| **Blended (Bayesian)**    | **   +104 K** | — |
