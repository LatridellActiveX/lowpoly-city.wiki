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
