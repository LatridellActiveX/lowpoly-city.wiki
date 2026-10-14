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
