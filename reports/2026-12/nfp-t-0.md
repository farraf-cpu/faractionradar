# NFP prediction — target 2026-12-04 (T-0)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-12-04T19:05:07.942651+00:00

## Final pick

**+107K jobs**

- 68% CI: [+76, +138] K · sigma source: prior (blended RMSE)
- 95% CI: [+45, +169] K
- Lean vs consensus: SLIGHTLY ABOVE consensus

## Market outcome distribution (source: `kalshi-ladder`)

| Jobs count | Probability |
|------------|-------------|
| <=25K | 16.5% |
| 25-75K | 22.0% |
| 75-125K | 36.0% **(modal)** |
| 125-175K | 16.5% |
| 175-225K | 9.0% |
| 225K+ | 0.0% |



## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | ~40 K (best sub-model, markets) |
| Resolved predictions | 3 |
| Empirical MAE | 99.0 K |
| Hit rate (ourCall closest) | 33% (1/3) |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +92 K | ~55 K |
| Prediction markets (avg)  |    +107 K | ~40 K |
| ML ensemble (revised)     |     +34 K | — |
| First-print ensemble      |    +161 K | — |
| Bridge models median      |    +108 K | — |
| Sector decomposition (11) |    +116 K | — |
| Grand median (all models) |    +106 K | — |
| **Blended (Bayesian)**    | **   +107 K** | — |
