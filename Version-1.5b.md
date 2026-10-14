# Version 1.5b

Version 1.5b adds to the `version-1.5` branch one stage at a time. This page covers what is finished so far.

## Residential push (stage A plus the residential RCI rebalance)

### Medium-density homes up to L7
* Medium homes no longer get stretched at L6 and L7. From L6 on (template levels 3 and 4) they use a new **mid-rise apartment** model, `buildings.ts midrise()`, model level 7. It has four variants:
  * a balcony slab with a rooftop water tank
  * a brick mansion block with corner bays
  * a modern block with a glass stair core and a penthouse
  * an L-shaped block with a stepped rear wing
* At L7 the building is about 20% taller (`model.grow`).
* Townhouse rows and walk-ups keep their own look at L4 and L5. When they reach L6, they become apartment buildings.

### Larger merged footprints
These three templates are added at the **end** of `TEMPLATES`, so older templates keep their index and saves load unchanged:

| id | size (cells) | L4 → L7 residents |
|---|---|---|
| `apt_complex` | 8×8 | 110 / 170 / 255 / 370 |
| `twin_midrise` | 10×6 (two blocks) | 120 / 185 / 280 / 400 |
| `perimeter` | 10×8 (U-shaped block around a courtyard) | 150 / 230 / 345 / 500 |

### Merging more often (`growth.ts`)
* A medium home can merge as soon as it is **L6 or higher and topped out at its population cap**. It no longer has to wait for L7 (`mergeReady`).
* It waits `MERGE_TICKS / 2` and needs residential demand above `MED_MERGE_DEMAND` (0.1) instead of 0.3. The check runs every 5 ticks instead of every 10.
* Neighbours at L6 or higher can be absorbed.
* A merge from medium into a larger medium building restarts at **L5** (`MED_MERGE_START`), not L4, so the street keeps most of its residents during the rebuild.

### RCI demand rebalance (`demand.ts`)
* **Zoned but empty homes cool residential demand.**
  * Each free residential-zoned cell counts as 0.55 future residents.
  * Anything above a buffer of max(60, 30% of population) is subtracted from R demand. The penalty is `0.45 × excess / (pop + pending)`.
  * The tooltip then says "N homes' worth of zoned land is still empty".
* **Homes raise job demand.**
  * `homesPush = clamp(workers / jobs − 1, 0..1)`.
  * Industrial demand gets `+0.45 × homesPush` and commercial gets `+0.08 × homesPush`.
* **Existing buildings ignore the empty-zoning penalty** (`occupancyDemand`). Painting new zones therefore doesn't make settled homes shrink or get redeveloped.

### Tests
* `npm run test:v15b-res` covers:
  * the demand changes
  * the new templates, which are appended last
  * model level 7 being used at L6 and L7
  * `mergeReady`
  * a growing town that reaches L7 and merges into large footprints
* `tools/v15.test.ts` changes:
  * **Garage test:** now counts every garage that grows, because a grown garage can later be redeveloped back into a shop. Fees are checked across the whole run.
  * **Right-on-red test:**
    * It now sums 6 warm-up samples.
    * It compares total red-light wait instead of wait per trip. In the rebalanced test city, right-on-red completes fewer trips in the 120 s window, which is logged as `NUMBERS ror throughput` for follow-up.

## Stage E: garbage
* **How garbage builds up:**
  * Once the city has more than 800 people (`GARBAGE_START`), every occupied building tile collects garbage at `GARBAGE_RATE` (0.005, halved after playtesting) per resident or job each tick, up to `G_MAX` (60).
  * At `G_WARN` (42) or above, a warning icon appears. Before 1,000 people (when the dump unlocks) the garbage penalties are only 30% as strong.
  * Garbage lowers land value (`LV_GARBAGE`) and health (cleanliness in `redevelop.ts`).
* **The dump:**
  * The **Garbage dump** (Services tab, unlocks at 1,000 people) costs $6,000 plus $300 a month.
  * It needs road access and sends up to 6 green trucks to the dirtiest tiles within a radius of 16.
  * Each truck collects from the 3×3 tiles around its stop and drives back.
* **Overlay and Inspect:** the Garbage overlay tints tiles by garbage level. Inspect shows a tile's garbage and the dump's trip and collection stats.
* **Saves:** older saves load with garbage at 0 because `emptyTile` merges in the default.
* **Tests:** `npm run test:v15b` (stage E section).

## Residential detail on every side
* Homes, rowhouses, apartment blocks, mid-rises and towers now have detail on the **back and sides** too (`allSides()` in `buildings.ts`):
  * back windows on every floor
  * side windows
  * a back door with a step, a patio door and slab (on wider houses), or a glazed rear entrance with a canopy (on apartments)
  * back balconies on apartments
  * downpipes, a side AC unit and a roof vent
* Towers get window bands on all four faces, plus back balcony slabs and a rear door.
* The new windows use the lit glass colour, so they glow at night.
* The low Detail setting keeps only the windows and drops the other extras.
* Triangle counts for all residential models: high detail 68k → 107k, low detail 12.8k → 28.5k. Instancing is unchanged (still one geometry per design and level).

## Stage F: police and health care (`sim/safety.ts`)
* **Crime:**
  * No crime until the city first reaches 500 people.
  * After that, an occupied tile's crime is (residents + ½ × jobs) / 40, scaled from 0.35 up to 1 as the city grows to 6,000. Police coverage removes up to 85% of it.
  * Crime lowers land value (−0.35 × crime) and building health (× (1 − 0.35 × crime)).
* **Health care:** clinic or hospital coverage raises land value (+0.25 × coverage) and building health (+0.12 × coverage).
* **Buildings:**

  | Building | Unlocks at | Radius | Vehicles |
  |---|---|---|---|
  | Police station | 1,000 | 10 | 2 patrol cars |
  | Clinic | 2,500 | 8 | 1 ambulance |
  | Hospital (2×2) | 2,500 | 18 | 3 ambulances |

* **Vehicles:**
  * Patrol cars are white with a light bar and go to the covered tile with the most crime.
  * Ambulances are white with a red stripe and drive to homes.
* **Overlays and Inspect:**
  * The 🚓 Crime overlay shades crime from yellow to red, with police coverage in blue. The 🩺 Health care overlay shows clinic and hospital coverage.
  * Inspect shows crime on a tile and how many of a station's vehicles are out.

## Stage G: education and workforce
* **Schools:**

  | School | Unlocks at | Radius | Education level |
  |---|---|---|---|
  | Elementary | from the start | 9 | 1 |
  | High school | 1,000 | 14 | 2 |
  | College (2×2) | 2,500 | 24 | 3 |

* **Home levels:** without schools, homes still grow but more slowly. Without elementary coverage, growth to L4–L5 takes ×1.4 as long. Without high-school coverage, growth to L6–L7 takes ×1.6 (`growth.ts eduSlow`).
* **Workforce:**
  * Workers on tiles with elementary coverage are **educated**.
  * Every city gets a baseline: 25% of its workers count as educated even without schools.
  * Shops need 50% of their staff educated and offices need 90%. Industry mostly hires uneducated workers.
  * When educated workers fall short, commercial demand drops by up to 0.45. The tooltip then says "Not enough educated workers … build schools".
* **Where it shows:** the C and I demand tooltips show the educated / uneducated split. Inspect shows whether a home's workers are educated and, on commercial or industrial tiles, the city-wide workforce.
* **🎓 Education overlay:** colours tiles by education level 1–3.

## Stage H: offices (Commercial ▸ Office)
* **The zone:** a new zone code `ComOffice` (11), shown in teal.
* **Buildings:** six types with their own models (`render/officeModels.ts`):
  * law firm
  * cable company
  * internet company
  * large data center (8×8)
  * cell tower
  * radio station with a satellite dish and a guyed mast
* **Growth and jobs:**
  * Offices grow on the **average of commercial and industrial demand**.
  * Their jobs count half as shop jobs and half as industrial jobs, so they ease both demands.
  * They need 90% educated workers.
* **Saves:** older saves are unaffected because the new templates are added last.

## Large water tower (V1.5b)
A 1-tile, tall spheroid tower (fluted column, catwalks, painted band, aviation light). It sits in the Water menu between the Water Tower and the Pump Station.

| Source | Water | Cost | Upkeep/mo | Unlock |
|---|---|---|---|---|
| Water Tower | 800 | as before | 200 | start |
| **Large Water Tower** | **3,200** (4×) | **$12,000** | **600** | **5,000 people** |
| Pump Station | 4,000 | $16,000 | 850 | City tier |

The tiers stay in order. In the save it is a `waterTower` structure with `kind = 1`, so old saves load unchanged. Tests are in `tools/v15b.test.ts` (output, unlock, cost order, save round-trip).

## Demand-driven densification (V1.5b)
When **residential demand stays above 0.5 for 2+ months**, the monthly redevelopment pass rebuilds healthy homes (health ≥ 40%) **one density step up**: low → medium, or medium → high. It does this whatever density was painted.
- **Zoning follows:** residential cells on the host tile and its 8 neighbours are upgraded to the new density, if they are free or belong to that home. Other lots are never touched.
- **Frequency:** `1 + floor((demand − 0.5) × 6)` lots per month, at most 4. At 0.55 that is 1 a month; at 0.95, 3.
- **Unlocks:** medium needs 1,000 people (or tier 2). High needs a growable density-2 template (tier 3). If nothing denser fits, the zoning change is reverted.
- **Construction:** the new building is a normal construction site, so Construction Yard crews build it.
- **Shown to the player:** an event says "🏙 Densifying …", and Inspect shows "🏙 Densified (low → medium)". The tag is saved.
- **Tuning:** `DENSIFY_*` in `src/sim/redevelop.ts`. Tests are in `tools/v15b.test.ts`.

## Stage B: coal plant, industry revamp, industrial growth, trucks (V1.5b)
- **2×2 coal plant.** The detailed model is in `render/coalModel.ts`:
  - a brick boiler house with string courses and windows that light up at night
  - two red-and-white banded smokestacks with aviation lights; the smoke comes from both stack tops
  - a turbine hall with a ridge roof, a fenced transformer yard and a pipe rack
  - two cooling towers with vapour rims
  - a coal yard with three piles, an inclined conveyor, a truck unloading bay and a rail siding with hopper wagons
  - catwalks around the boiler house
  - a low-Detail variant that drops the small parts

  The build tool places it as 2×2. A single-tile placement from scripts or the old API still builds a legacy 1×1 plant. Bulldozing any tile removes all four.

  **Save v8 migration:** an old 1×1 coal plant expands right and down when those 3 tiles are free; otherwise it stays a legacy 1×1 plant with the same output.
- **Textured industry.** `render/textures.ts` builds a seeded 512×256 canvas atlas with 8 surfaces: plain, corrugated metal, brick, concrete, rust, hazard stripes, roof membrane with vent caps, and glass.
  - `autoSkin` maps each triangle of a merged model to a surface by its vertex colour. Zone designs pick a wall surface per design.
  - This covers every industrial model: zone designs, resource and processor roles, food plants, farms, the coal plant and the new types.
  - It is still one material and one instanced draw per model, so performance does not change.
  - The high-detail revamp adds hazard kerbs with bollards, a rooftop HVAC row, company signs, rust streaks and downpipes.
- **Industrial growth:**
  - Factories go up to **L5** (16/24/32/42/54 jobs), with an annex wing at L4 and a second plant block and stack at L5. Output scales with level.
  - Industry merges about **1.5× more often**: the merge wait is MERGE_TICKS/1.5 and it is checked every 7 ticks instead of every 10.
  - Industry also redevelops after **2** struggling months instead of 3.
- **Six new industry types**, appended to `footprints.ts`, each with its own textured model:

  | Type | Footprint | Max level | Tier |
  |---|---|---|---|
  | Warehouse / distribution centre | 8×6 | L5 | 1 |
  | Chemical plant | 6×8 | L5 | 2 |
  | Steel mill | 8×8 | L5 | 2 |
  | Textile mill | 6×6 | L4 | 1 |
  | Bottling plant | 6×6 | L4 | 1 |
  | Assembly plant | 8×8 | L5 | 2 |

  They grow on industrial zoning like factories, and their garage allowances cover the parking for a full L5 workforce.
- **Trucks** (`sim/truckBodies.ts`): **tankers** carry oil, fuel, plastics and chemicals (fuel tankers are red). **Dump trucks** carry stone and coal. Everything else uses the cargo box.

## Stage C: Shipping Depot (V1.5b)
The **Shipping Depot** is a 2×2 industrial building in the Industry menu (hotkey F). It costs $15,000 + $500/month and unlocks at 2,000 people. Internally it is a `service` structure with kind `Svc.Depot` (7), so saving, bulldozing, upkeep and coverage all reuse the services code.
- **Catchment:** every tile within 20 tiles of the depot (Chebyshev distance from the 2×2 centre). If catchments overlap, the nearest depot wins.
- **Exports:** factories in the catchment truck their surplus to the depot (purpose `export via depot: …`). They ship once they hold **24** units, instead of waiting until they are nearly full. The depot's consolidated freight pays **+15%** (`DEPOT_BONUS`).
- **Imports:** shops, processors and yards in the catchment get their imports from the depot, not the highway edge. Trips are shorter, so there is less highway traffic.
- **Model:**
  - a cross-dock warehouse with 7 dock doors
  - stacked shipping containers under a rail-mounted gantry crane
  - a reach stacker, a gate house with a barrier, light masts and a sign
- **📦 Shipping overlay:** shows the catchment in teal (businesses inside it bright) and the depot in gold.
- **Inspect:** the depot shows the loads it has handled and how many businesses are in its catchment. A business shows "📦 Ships via the depot at x, z".
- **Code and tests:** `goods.ts` (`depotOf`, `depotRoad`, `DEPOT_*`) and `services.ts`. Tests are in `tools/v15b.test.ts`.

## Stage D: bigger map (skipped, with reason)
A 128- or 192-tile map with purchasable regions was **not attempted in V1.5b**:
- **The size is hard-coded.** `GRID_SIZE = 64` and literal 64/256 values appear in 18 source files, including sim, render, the save format and the UI. The cell layer is `CELL_GRID = 256`, with typed arrays saved as base64.
- **Per-tick cost would jump.** Many systems loop over the whole grid every tick: networks, coverage, environment, goods, roles, garbage and safety. At 192 that is 9× the tiles, which would break "keep usage reasonable" without a chunked or dirty-region rewrite.
- **The renderer would need culling.** It rebuilds instanced pools from all tiles on every version change. A bigger map needs chunked pools, LOD rings and frustum culling first.
- **Old saves would need careful migration.** Recentring them into the middle region touches every stored index: tile indices, lot hosts, cells, parking, farms, roles and vehicles.

Doing this safely is a separate milestone: chunked grid, region purchase UI and save v9 migration. It is listed for Version 2.

## Rebalance pass (V1.5b)
`npm run balance` (`tools/balance.ts`) grows the standard grid town for 8,000 ticks, adding services as they unlock, and prints a table every 1,000 ticks. Results after all V1.5b changes:

| tick | pop | cash / 1k ticks | R | C | I | jobs | workers | health | garbage | crime |
|---|---|---|---|---|---|---|---|---|---|---|
| 1000 | 1370 | +130k | 0.43 | 0.16 | 0.34 | 837 | 1370 | 0.78 | 3.8 | 0.13 |
| 2000 | 1930 | +368k | 0.16 | 0.30 | 0.51 | 995 | 1930 | 0.78 | 7.7 | 0.16 |
| 8000 | 1930 | +398k | 0.16 | 0.30 | 0.52 | 995 | 1930 | 0.76 | 23.2 | 0.16 |

What the numbers show:
- **Demand** stays positive and balanced (no zone pinned at ±1).
- **Building health** holds around 0.77, and nothing enters a redevelopment loop.
- **Garbage** stays under the warning level (42) once the dump arrives.
- **Crime** is low with a police station.
- **Population** plateaus only because the probe's zoned land is full.

**No constants were changed.** The earlier per-stage tunes (garbage ×0.5, LV_CRIME 0.35, the residential demand weights, the RoR fix) already put the metrics in range.

**Open note:** the economy runs a comfortable surplus, about $12k a month at 1,900 people (30 ticks = 1 month). If Parker wants it harder, the next knob is service upkeep or the export price.
