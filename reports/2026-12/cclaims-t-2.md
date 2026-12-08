# Continuing Claims prediction — target 2026-12-10 (T-2)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-08T22:01:23.841416+00:00

## Final pick

**1.73M** continuing unemployment claims (SA)

- Regime: typical persistence
- 68% CI: [1.70M, 1.75M] · sigma source: empirical (n=10) (prior was 0.03 K)
- 95% CI: [1.68M, 1.77M]
- Lean vs consensus: no consensus
- Sub-models used: trend


## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 0.03 K |
| Resolved predictions | 10 |
| Empirical MAE | 0.0 K |
| Hit rate (ourCall closest) | 0% (0/10) |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 20K |
| trend | 1.73M | 30K |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of consensus (~20K) + FRED
CCSA 4-week trend (~30K). Weekly cadence like Initial Claims.

## Relationship to Initial Claims

Continuing = pool of people still on benefits after initial filing.
Rising Continuing alongside flat Initial usually means hiring has slowed
(people can't find new jobs after being laid off). Directional cross-check
for the labor-market interpretation of Initial Claims.

## Phase 2 targets

- **Initial Claims spread** — Continuing / Initial ratio; ratio rising =
  hiring softening
- **Insured Unemployment Rate** — Continuing / Covered Employment; direct
  labor-slack metric

## Change log

- **v1-simple-blend (2026-09-03)** — first ship. 20th event covered.
