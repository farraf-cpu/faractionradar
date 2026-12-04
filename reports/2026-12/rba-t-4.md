# RBA Cash Rate prediction - target 2026-12-08 (T-4)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-04T02:29:29.552226+00:00

## Final pick

**4.60%** RBA Cash Rate

- 68% CI: [4.45%, 4.75%] · sigma source: prior (inverse-MAE)
- 95% CI: [4.30%, 4.90%]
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
| anchor | 4.60% | 0.15pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01AUM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 5 (AUD expansion) rate-decision predictor. RBA MPC meets
~11x/year (2024 reform reduced from monthly except January). 25bp
buckets match FOMC/ECB/BOE/BOJ for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-04)** - first ship. Phase 5 AUD expansion opens.
