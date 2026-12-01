# Factory Orders prediction — target 2026-12-03 (T-2)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-01T07:14:41.914381+00:00

## Final pick

**+0.6%** m/m Factory Orders (total manufacturers' new orders)

- Regime: modest expansion
- 68% CI: [+0.35%, +0.88%] · sigma source: prior (inverse-MAE)
- 95% CI: [+0.09%, +1.15%]
- Lean vs consensus: above consensus by 0.22pp
- Sub-models used: consensus, trend


## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 0.30 pp |
| Resolved predictions | 1 |
| Empirical MAE | 0.100 pp |
| Hit rate (ourCall closest) | 0% (0/1) |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | +0.40% | 0.30pp |
| trend | +0.98% | 0.50pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
AMTMNO 3-month trend.

## Positioning

Full M3 Survey report from Census — adds nondurable orders + revised
durables + inventories on top of the advance Durable Goods print
already released ~5-7 business days earlier. Aircraft-order cycles
make headline volatile; ex-transportation is the cleaner signal
(Phase 2 sub-model).

## Change log

- **v1-simple-blend (2026-12-01)** — first ship.
