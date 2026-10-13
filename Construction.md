# Construction (PR 4)

Code: `Simulation.step()` in `src/sim/simulation.ts` and `addConstruction()` in `src/render/cityRenderer.ts`.

When a lot is ready to grow (it has been serviced long enough, passes its demand and tax roll, and has spare power and water), it doesn't jump a level straight away. It starts a **construction stage** of 10 ticks (`CONSTRUCT_TICKS`). The capacity is reserved at that moment.

- Work only advances on ticks where the lot has **road, power and water**. If one goes missing, the site pauses but keeps its progress.
- When the stage finishes, the level goes up. Homes then get a move-in car from the highway, and new shops open with 4 units of stock.
- **Visuals:** the next level's building rises inside the scaffold, with its height scaled by progress and its colours washed out like raw concrete. Around it are a yellow scaffold sized to the finished building and a tower crane in the back corner whose jib swings slowly. An upgrade replaces the old building with a site.
- The info panel shows "🏗 Under construction: 60%", and adds "paused" when a utility is missing.
