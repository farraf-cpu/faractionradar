# RIKSBANK Policy Rate prediction - target 2026-12-17 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-10T15:37:50.923015+00:00

## Final pick

**2.03%** RIKSBANK Policy Rate

- 68% CI: [1.73%, 2.33%] · sigma source: prior (inverse-MAE)
- 95% CI: [1.43%, 2.63%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 10.6% |
| +25bp hike | 23.3% |
| hold | 32.3% **(modal)** |
| -25bp cut | 23.3% |
| -50bp cut | 8.7% |
| -75bp or deeper | 1.9% |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | 2.03% | 0.30pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IR3TIB01SEM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 9 (SEK expansion) rate-decision predictor. RIKSBANK meets
~~6x/year. 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-10)** - first ship. Phase 9 SEK expansion opens.
