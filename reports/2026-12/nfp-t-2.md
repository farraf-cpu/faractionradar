# NFP prediction — target 2026-12-04 (T-2)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-12-02T12:20:41.810127+00:00

## Final pick

**+108K jobs**

- 68% CI: [+77, +139] K · sigma source: prior (blended RMSE)
- 95% CI: [+46, +169] K
- Lean vs consensus: MODESTLY ABOVE consensus

## Market outcome distribution (source: `kalshi-ladder`)

| Jobs count | Probability |
|------------|-------------|
| <=25K | 18.0% |
| 25-75K | 15.5% |
| 75-125K | 41.0% **(modal)** |
| 125-175K | 17.0% |
| 175-225K | 8.5% |
| 225K+ | 0.0% |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +92 K | ~55 K |
| Prediction markets (avg)  |    +107 K | ~40 K |
| ML ensemble (revised)     |     +14 K | — |
| First-print ensemble      |    +172 K | — |
| Bridge models median      |    +121 K | — |
| Sector decomposition (11) |    +121 K | — |
| Grand median (all models) |    +118 K | — |
| **Blended (Bayesian)**    | **   +108 K** | — |
