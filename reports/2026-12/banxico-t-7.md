# BANXICO Policy Rate prediction - target 2026-12-18 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-11T09:22:27.814890+00:00

## Final pick

**5.22%** BANXICO Policy Rate

- 68% CI: [4.22%, 6.22%] · sigma source: prior (inverse-MAE)
- 95% CI: [3.22%, 7.22%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 35.4% **(modal)** |
| +25bp hike | 9.6% |
| hold | 9.9% |
| -25bp cut | 9.6% |
| -50bp cut | 8.8% |
| -75bp or deeper | 26.6% |



## Empirical accuracy (live)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 1.00 pp |
| Resolved predictions | 0 (first resolution pending) |
| Empirical MAE | — |
| Hit rate (ourCall closest) | — |

Empirical MAE + hit-rate auto-populate as predictions resolve. Once
count >= 5 the CI sigma will switch from the prior to the
empirical value.


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | 5.22% | 1.00pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01MXM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 13 (MXN expansion) rate-decision predictor. BANXICO meets
~8x/year. 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-11)** - first ship. Phase 13 MXN expansion opens.
