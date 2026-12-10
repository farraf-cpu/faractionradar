# Export Prices prediction — target 2026-12-17 (T-7)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-10T07:04:46.057543+00:00

## Final pick

**+0.6%** m/m Export Prices (ex food + energy)

- Regime: strong export price gains
- 68% CI: [+0.46%, +0.76%] · sigma source: prior (inverse-MAE)
- 95% CI: [+0.31%, +0.91%]
- Lean vs consensus: no consensus
- Sub-models used: trend


## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 0.15 pp |
| Resolved predictions | 3 |
| Empirical MAE | 0.667 pp |
| Hit rate (ourCall closest) | 0% (0/3) |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 0.08pp |
| trend | +0.61% | 0.15pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
IQ 6-month m/m trend.

## Positioning

Export Prices (ex food + energy) is the Fed's actual inflation focus.
Headline CPI is noisier from oil/food volatility; Export Prices strips
those to show underlying inflation trend. Sticky-Fed indicator —
prints >0.3% m/m sustain hawkish pressure; <0.2% opens easing path.

## Change log

- **v1-simple-blend (2026-12-10)** — first ship.
