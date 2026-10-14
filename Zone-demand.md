# Zone demand (RCI) (PR 4)

Code: `src/sim/demand.ts`. The bars are drawn by `src/ui/demandBars.ts`, at the bottom-left of the screen.

Each zone has a demand from −1 to +1, recomputed every tick. It **multiplies growth**: `growth × clamp(0.6 + demand, 0, 1.6)`. So growth **stops** at −0.6 or below, runs at about 60% at 0, and reaches 160% at +1.

| Zone | Pushed up by | Pushed down by |
|---|---|---|
| 🟩 Residential | spare jobs (jobs − 55% of residents) | unemployment, pollution (low average desirability) |
| 🟦 Commercial | customers (each resident supports 0.22 shop jobs) | too many shops, empty shelves |
| 🟨 Industrial | idle workers, shops waiting for goods, a highway for exports (+0.15) | lots of factory jobs relative to population, no highway (−0.2) |

**Taxes:** every point above the 9% default takes 0.04 off that zone's demand, and every point below adds 0.04.

Hovering a bar shows its % value and the **main driver**, for example "12 unfilled jobs attract new residents" or "3 shops have empty shelves — need goods". Bars grow up for positive demand and down, dimmed, for negative. Demand isn't saved because it's always recomputed.

## PR 5 commercial retune
PR 4 showed commercial demand at −1 in a town of about 120 people with a couple of shops. The changes:
- `SHOP_JOBS_PER_RESIDENT` went from 0.22 to 0.35.
- The base went from 0.25 to 0.35.
- The imbalance term is divided by `max(40, pop·0.3)`, which is gentler than before.
- Empty shelves only count once the population reaches 300, and they can lower demand by at most 0.3. Industry gets a matching extra push from empty shelves.

Residents also only count once their move-in car arrives (see [[Traffic]]).

## PR 5 residents per level and medium density
Homes now hold **5 / 10 / 20 / 40 / 70** residents at levels 1–5 (`RESIDENTS_AT` in `rules.ts`). Power, water and tax for a home scale with **residents ÷ 5** (`sizeUnits`), so the cost per resident stays the same and demand per capita doesn't change. The RCI maths counts residents directly.

A home can grow to level 4 or 5 only if all of these hold:
| Level | Population tier | Desirability | R demand |
|---|---|---|---|
| 4, rowhouses | Town (2,000) | ≥ 1.2 (a park nearby, no pollution) | > 0 |
| 5, apartments | City (10,000) | ≥ 1.5 | > 0 |

Saves don't need a migration. Existing level 1–3 homes keep their level, but a level-3 home now holds 20 people instead of 15.

## PR 6: what new industry turns into
The Industry demand tooltip and the Inspect panel on an industrial lot say what will grow next. For example, "Food demand: 12 farm levels wanted, 4 built — new industry favours farms", or "Food supply is keeping up — new industry favours factories". See [[Shipping]].

## V1.5b residential rebalance
* Empty residential zoning lowers R demand once it exceeds a buffer.
* Homes without enough jobs raise I demand strongly and C demand a little.
* Details are on the [[Version 1.5b|Version-1.5b]] page.
