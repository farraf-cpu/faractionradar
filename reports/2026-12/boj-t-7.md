# BOJ Policy Rate prediction - target 2026-12-18 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-11T18:36:19.614134+00:00

## Final pick

**1.23%** BOJ Policy Rate

- 68% CI: [1.08%, 1.38%] · sigma source: prior (inverse-MAE)
- 95% CI: [0.93%, 1.53%]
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
| anchor | 1.23% | 0.15pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01JPM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF integration for outcome probabilities.

## Positioning

First Phase 4 (JPY expansion) rate-decision predictor. BOJ MPC meets
~8x/year. Post-2024 exit from NIRP, BOJ moves in 15-25bp steps.
25bp buckets match FOMC/ECB/BOE for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-11)** - first ship. Phase 4 JPY expansion opens.
