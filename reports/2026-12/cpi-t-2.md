# CPI prediction — target 2026-12-10 (T-2)

**Model version:** `v1.3-kalshi-ladder-dist`
**Published:** 2026-12-08T22:01:21.687637+00:00

## Final pick

**+0.0% m/m**

- 68% CI: [-0.05%, +0.08%] · sigma source: prior (inverse-MAE)
- 95% CI: [-0.11%, +0.14%]
- Lean vs consensus: above consensus by 0.12pp
- Sub-models used: consensus, market, trend


## Market outcome distribution (source: `kalshi-ladder`)

| CPI m/m | Probability |
|---------|-------------|
| -0.1% | 97.5% **(modal)** |
| 0.0% | 2.0% |
| +0.1% | 0.0% |
| +0.2% | 0.0% |
| +0.3% | 0.0% |
| +0.4% | 0.0% |
| +0.5% | 0.5% |

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | -0.10% | 0.08 pp |
| cleveland_fed | — | 0.06 pp |
| market | +0.00% | 0.12 pp |
| trimmed_mean | — | 0.10 pp |
| trend | +0.25% | 0.15 pp |

## Method

`v1.1-simple-blend`: inverse-MAE-weighted mean of up to 4 sub-models.
Consensus + Kalshi market + FRED trimmed-mean CPI + FRED CPIAUCSL 6-mo
trend. Weights are `1 / MAE`, so tighter historical sources dominate.
CI is inverse-variance-combined sigma. `TRMMEANCPIM159SFRBDAL` (Dallas
Fed 8% trimmed mean m/m) added in v1.1 as a mean-reverting anchor that
excludes the top + bottom 8% of price change tails — historically
forecasts headline m/m with ~0.10pp MAE.

Phase 2 target adds Cleveland Fed nowcast + shelter/energy carve-outs
and restructures as a proper Bayesian blend with regime-aware weights.
