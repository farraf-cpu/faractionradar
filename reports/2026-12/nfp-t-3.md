# NFP prediction — target 2026-12-04 (T-3)

**Model version:** `v1.1-bayesian-blend-ladder-dist`
**Published:** 2026-12-01T04:34:12.969229+00:00

## Final pick

**+91K jobs**

- 68% CI: [+60, +122] K · sigma source: prior (blended RMSE)
- 95% CI: [+29, +153] K
- Lean vs consensus: IN LINE WITH consensus

## Caveats

The prediction-markets input is a hardcoded July baseline pending Kalshi ticker-mapping verification (Phase 1.5). Consensus is live from ForexFactory; the point estimate is anchored to live consensus + first-print model output. The markets weight will refresh once real ticker mapping lands.
## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| Bloomberg consensus       |     +94 K | ~55 K |
| Prediction markets (avg)  |     +82 K (stale, see caveat) | ~40 K |
| ML ensemble (revised)     |     +29 K | — |
| First-print ensemble      |    +147 K | — |
| Bridge models median      |    +121 K | — |
| Sector decomposition (11) |    +121 K | — |
| Grand median (all models) |    +116 K | — |
| **Blended (Bayesian)**    | **    +91 K** | — |
