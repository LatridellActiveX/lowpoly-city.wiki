# Construction (PR 4)

Code: `Simulation.step()` in `src/sim/simulation.ts` and `addConstruction()` in `src/render/cityRenderer.ts`.

When a lot is ready to grow (it has been serviced long enough, passes its demand and tax roll, and has spare power and water), it doesn't jump a level straight away. It starts a **construction stage** of 10 ticks (`CONSTRUCT_TICKS`). The capacity is reserved at that moment.

- Work only advances on ticks where the lot has **road, power and water**. If one goes missing, the site pauses but keeps its progress.
- When the stage finishes, the level goes up. Homes then get a move-in car from the highway, and new shops open with 4 units of stock.
- **Visuals:** the next level's building rises inside the scaffold, with its height scaled by progress and its colours washed out like raw concrete. Around it are a yellow scaffold sized to the finished building and a tower crane in the back corner whose jib swings slowly. An upgrade replaces the old building with a site.
- The info panel shows "🏗 Under construction: 60%", and adds "paused" when a utility is missing.

## Construction Yard and crews (PR 5)

**Build a Construction Yard first** (Industry ▸ 🏗️ Construction Yard, $2,500 + $120/month). It's built instantly and owns **4 construction trucks** (orange, carrying bricks and pipes).

- When a zoned lot starts a construction stage, the site waits (`tile.crew = false`) until a crew truck from a yard reaches it by road. Routes use A* in `traffic.findPath`. Only then does the work count down.
- `Crews.tick` (`sim/industry.ts`) serves waiting sites nearest-yard-first. It only sends trucks to sites that have road, power and water, and uses the nearest yard with a free truck. The truck then drives back, and its slot is only free again once it's home. **More yards = more trucks = faster growth.**
- Waiting sites show an orange **cone** icon. Inspect shows "🚧 Waiting for construction crew" and the "Construction crew on site" requirement bar.
- With no yard, nothing finishes building, and a hint repeats in the notifications.
- Utilities (plants, towers, turbines) and the yard itself are still built instantly.
- Old saves (v4): sites that were already underway count as having their crew on site.

### Cranes (PR 5 fix)
The crane mast stands in the lot's back-left corner (away from the road, kept inside the tile). Its jib is aimed at the centre of the construction frame and stretched so the hook hangs over it, with only a small ±0.15 rad sway. Zoned lots are always 1×1, and the 2×2 nuclear plant is placed finished, so it never gets a crane.

## PR 6
- Each Construction Yard has a base fleet of **8 trucks** (old saves get 8 too).
- One truck visit covers every building waiting within one tile of where it parks.
