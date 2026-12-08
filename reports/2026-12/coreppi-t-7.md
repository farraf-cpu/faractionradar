# Core PPI prediction — target 2026-12-15 (T-7)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-08T22:01:22.361620+00:00

## Final pick

**+0.3%** m/m Core PPI (ex food + energy)

- Regime: elevated core wholesale inflation
- 68% CI: [+0.19%, +0.49%] · sigma source: prior (inverse-MAE)
- 95% CI: [+0.04%, +0.64%]
- Lean vs consensus: no consensus
- Sub-models used: trend


## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 0.15 pp |
| Resolved predictions | 3 |
| Empirical MAE | 0.167 pp |
| Hit rate (ourCall closest) | 0% (0/3) |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 0.08pp |
| trend | +0.34% | 0.15pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
PPIFES 6-month m/m trend.

## Positioning

Core PPI (ex food + energy) is the Fed's actual inflation focus.
Headline CPI is noisier from oil/food volatility; Core PPI strips
those to show underlying inflation trend. Sticky-Fed indicator —
prints >0.3% m/m sustain hawkish pressure; <0.2% opens easing path.

## Change log

- **v1-simple-blend (2026-12-08)** — first ship.
