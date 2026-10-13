# Upcoming Features — Design Proposals

Proposed features for after Milestone 2 (traffic) and Milestone 3 (economy),
or slotted in wherever they fit. Each one is scoped to the sim/render/ui
split: sim owns the rules, render owns the look, ui owns the controls.

---

## 1. Day/Night Cycle

**Goal:** Make the city feel alive. Pure visual payoff, zero simulation changes.

**Design:**
- A global time-of-day value (0..1) advances with the tick clock. A full cycle
  takes ~2 minutes at 1x speed, so it's noticeable without being distracting.
- The render layer lerps sun color and intensity, sky background, and ambient
  light across the cycle. Dawn and dusk get warm tints.
- Buildings get lit windows at night: a separate instanced mesh of small
  emissive quads on building faces, faded in by the night factor. Street lamps
  along roads glow too.

**Code touches:**
- `render/`: new `dayNight.ts` or fold into `scene.ts`. Time derived from
  `world.tick`, so pausing the sim freezes the sky for free.
- `sim/`: none. This is the point.

**Acceptance:**
- Cycle runs at 1x/2x/3x, freezes on pause.
- No change to growth, networks, or stats.

---

## 2. Variable Wind

**Goal:** Turn turbine-vs-plant into a real decision instead of a math problem.

**Design:**
- One global wind value (0..1) that drifts with a slow random walk each tick,
  plus a gentle sine component so there are calm spells and gusty spells.
- Turbine output = `15 * wind`, rounded. At dead calm a turbine makes almost
  nothing; in a gale it's a plant-lite.
- HUD gets a small wind gauge next to the power meter so the player can see
  why their grid is browning out.

**Code touches:**
- `sim/`: add `wind: number` to `World`. `networks.ts` takes a wind factor
  when tallying turbine output. `POWER_OUTPUT` stays as the per-unit maximum.
- `sim/save.ts`: include `wind` in the save blob. Bump `SAVE_VERSION` to 2;
  the existing merge-over-defaults logic gives old saves a sane default.
- `ui/hud.ts`: wind gauge in the stats bar.

**Balance notes:**
- Average wind ~0.5 keeps the turbine's long-run output near today's 15,
  but the variance is the gameplay. Consider a cheap "wind forecast" readout
  (next 30 seconds of wind) as a later nicety.

**Acceptance:**
- Turbine output visibly varies over a minute of play; plants are unaffected.
- A city running only on turbines browns out in calm spells.

---

## 3. Pollution and Desirability

**Goal:** Give zoning a strategic dimension. Industry next to homes should be
a bad idea.

**Design:**
- Each tick, compute a pollution value per tile. Industrial buildings and
  power plants emit pollution in a radius (e.g. 4 tiles, linear falloff).
  Wind turbines and water towers are clean.
- Each residential tile computes **desirability** = base − pollution + park
  bonus (see below).
- Growth rules change: a lot only grows while desirability is above a
  threshold. High desirability shortens the `happyTicks` needed per level;
  very high desirability could raise the effective max level.
- **Parks** (new structure type): cheap to place, small upkeep later, emit a
  desirability bonus in a radius. The antidote to industry.

**Code touches:**
- `sim/types.ts`: new `StructureType` `'park'`; new `ToolId` `'park'`.
- `sim/rules.ts`: pollution radii, desirability thresholds, park bonus in the
  balance constants next to the existing numbers.
- `sim/simulation.ts`: compute pollution/desirability per tick (O(tiles),
  same as the network pass), gate growth on it.
- `render/models.ts`: a park model (trees = cones on cylinders, a path slab).
- `ui/`: park tool button + hotkey; optional pollution overlay mode next to
  the existing utility overlays.

**Acceptance:**
- Homes built next to industry stall at low level or refuse to grow.
- A park placed in a polluted block visibly restarts nearby growth.
- No performance regression at 64x64.

---

## 4. Population Graphs

**Goal:** Let the player watch the city grow. `stats()` already computes
everything; this just remembers it.

**Design:**
- `Simulation` keeps a ring buffer of `CityStats` snapshots, one every 60
  ticks (~30 seconds at 1x). Cap the buffer (e.g. 500 entries) so memory
  stays flat forever.
- HUD gets a graphs panel (toggle button in the top bar) with canvas-drawn
  line charts: population, jobs, power demand vs capacity, water demand vs
  capacity.
- Hovering a point shows the tick timestamp ("day 12, 08:30" style if a
  day length is defined later).

**Code touches:**
- `sim/simulation.ts`: `history: CityStats[]` + `HISTORY_EVERY_TICKS`,
  `HISTORY_MAX` constants. Snapshots are plain data, cheap.
- `ui/hud.ts`: new panel, plain `<canvas>` drawing. No chart library needed.
- Save: history is session-only (not saved). Old saves unaffected.

**Acceptance:**
- Graphs update live, freeze on pause, never grow memory unbounded.
- Power demand line crossing capacity visibly precedes outage events,
  which teaches the player to read the grid.
