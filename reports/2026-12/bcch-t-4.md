# BCCH Policy Rate prediction - target 2026-12-15 (T-4)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-11T09:19:11.386848+00:00

## Final pick

**4.50%** BCCH Policy Rate

- 68% CI: [4.35%, 4.65%] · sigma source: prior (inverse-MAE)
- 95% CI: [4.20%, 4.80%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 0.6% |
| +25bp hike | 19.6% |
| hold | 59.5% **(modal)** |
| -25bp cut | 19.6% |
| -50bp cut | 0.6% |
| -75bp or deeper | 0.0% |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | 4.50% | 0.15pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01CLM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 22 (CLP expansion) rate-decision predictor. BCCH meets
~8x/year (monthly). 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-11)** - first ship. Phase 22 CLP expansion opens.
