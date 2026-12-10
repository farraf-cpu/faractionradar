# CNB Policy Rate prediction - target 2026-12-17 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-10T07:46:32.584378+00:00

## Final pick

**3.75%** CNB Policy Rate

- 68% CI: [3.60%, 3.90%] · sigma source: prior (inverse-MAE)
- 95% CI: [3.45%, 4.05%]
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
| anchor | 3.75% | 0.15pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01CZM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 19 (CZK expansion) rate-decision predictor. CNB meets
~8x/year. 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-10)** - first ship. Phase 19 CZK expansion opens.
