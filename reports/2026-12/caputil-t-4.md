# Capacity Utilization prediction — target 2026-12-16 (T-4)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-12T08:17:06.113433+00:00

## Final pick

**76.9%** Capacity Utilization Rate

- Regime: healthy utilization
- 68% CI: [76.53%, 77.33%] · sigma source: prior (inverse-MAE)
- 95% CI: [76.13%, 77.73%]
- Lean vs consensus: no consensus
- Sub-models used: anchor

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 0.20pp |
| anchor | 76.93% | 0.40pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED TCU
3-month mean anchor. Capacity Utilization is a slow-moving level series;
naive persistence (assume last-3-month mean) is a reasonable prior.

## Positioning

Fed G.17 release, published simultaneously with Industrial Production
(same day, same time). Cap Util measures actual-vs-sustainable-max output
across manufacturing + mining + utilities. Above ~80% signals inflationary
capacity pressure; below ~75% signals slack. Fed watches it as a
capacity-side inflation input alongside labor slack.

## Change log

- **v1-simple-blend (2026-12-12)** — first ship.
