# Building variation

Each zone has **5 designs**, and each design is built separately for **levels 1, 2 and 3**. That makes 15 models per zone and 45 in total, all in `src/render/buildings.ts`.

| Zone | Designs |
|---|---|
| Homes | gable cottage with chimney · hip roof with porch · modern flat-roof (balconies at level 3) · saltbox with garage and fence · A-frame with dormer |
| Shops | corner shop with awning and sign · diner with pole sign · glass-banded office · market hall with glass gable · stepped tower with antenna |
| Industry | saw-tooth warehouse and smokestack · tank farm · gable warehouse with loading dock and fence · heavy plant with striped stacks and silo · workshop with crates |

Higher levels add floors, a bigger footprint and extra details, and those are built into the geometry, so windows don't get stretched.

## Colours without losing instancing
Each model is split into three instanced meshes:
- **walls** are white geometry, and the per-instance colour is the wall colour
- **accent** covers roofs, awnings and tanks, tinted with an accent colour
- **fixed** covers windows, doors, signs and chimneys, which keep their own colours

## Deterministic picks
`pickLook(zone, x, z, seed)` hashes the tile coordinates and the city's seed to pick the design, wall colour and accent colour. A tile always gets the same look after reloading. If the tile to the west or north would get the same design, the pick moves to the next design, so neighbours differ. Buildings turn to face an adjacent road (atan2 of the road direction).

Buildings that aren't operating are drawn at 55% brightness.

## PR 5 detail pass and LOD
Every design now has a **high-detail** version: `buildDesigns('high')` runs the PR 4 builder plus `resDetails`, `comDetails` and `indDetails`.
- **All windows:** sills, lintels, side jambs and a mullion.
- **Homes:** stone plinth, door trim with a knob, two front steps, shrubs, gutters with downspouts (flat roofs get coping instead), a chimney with cap and pot, an AC unit and a mailbox. Bigger homes add balconies, and level 3 adds a satellite dish.
- **Shops and offices:** roof coping, mushroom vents, rooftop AC units, a glass entrance with steps and a canopy, downspouts and bollards. Level 2+ adds a blade sign and striped awnings; level 3 adds a rooftop billboard.
- **Industry:** a pipe run with elbows, a loading dock with bumpers and a ribbed roller door, a pressure tank on legs, roof vents, a ladder and a fence. Level 2+ adds a second tank, and level 3 adds pallets.
- **Utilities:** the power plant, wind turbine, water tower, pump station, nuclear plant and park all gained detail.

The **low** version is exactly the PR 4 model. The renderer keeps both sets of instanced pools. It fills the high set when Settings → Detail = High and the camera zoom is at least 0.8, and the low set otherwise. Instancing is unchanged: one shared geometry per design, level and part.

### Triangle counts (`npm run tricount`)
| Family | PR 4 | PR 5 |
|---|---|---|
| Residential (15 models) | 1,860 | 10,250 |
| Commercial (15) | 2,472 | 13,540 |
| Industrial (15) | 3,088 | 14,316 |
| Smallest single-building ratio | — | 2.46× |
| Road square / curve / sidewalk | 12 / 352 / 12 | 56 / 752 / 88 |
| Street markings / avenue markings | 24 / 72 | 60 / 144 |
| Bridge deck / railing / highway | 36 / 60 / 72 | 136 / 128 / 192 |
| New: crosswalk / manhole / drain | — | 84 / 108 / 60 |
| Power plant / turbine / water tower | 124 / 48 / 152 | 398 / 248 / 632 |
| Pump station / nuclear / park | 180 / 356 / 222 | 516 / 900 / 494 |
| Traffic signal pole (+ 6 lamps) | 24 + 12 | 408 + 6×100 |

## PR 5 medium-density homes (levels 4 and 5)
Each level has three variants, picked by design index modulo 3, and each is built to the same high and low detail standard as the other homes.
- **Level 4, rowhouses (40 residents):** three attached three-storey units, each with its own door, steps, shrub, chimney and front railing. Variant 0 has gabled roofs at alternating heights, variant 1 is flat-roofed brick with two-storey bay windows, and variant 2 has gambrel (mansard-style) roofs with dormers.
- **Level 5, small apartment blocks (70 residents):** five storeys with balconies, roof plant, an entrance canopy and a bike rack. Variant 0 is a slab block, variant 1 is brick with a glass stair core, and variant 2 has a ground-floor shopfront with an awning and a corner tower.

Triangle counts now cover all 25 residential models: 29,922 at high detail and 5,120 at low detail.

## PR 5 industry models (`render/industryModels.ts`)
- **Farm:** red barn with a gable roof, white X-braced doors and a hay-loft door; a silo with rings, a dome and a ladder; a tool shed, a tractor, hay bales and a back fence.
- **Crop fields:** tilled soil with furrows plus 8 crop ridges. The crop colour follows the season (spring green → summer → autumn gold → winter stubble), and each field has its own crop and ripeness offset. Wooden post-and-rail fences go on every edge not shared with the same farm.
- **Food plant, 3 variants:** (0) packing hall with a sawtooth roof, steel tanks and a conveyor; (1) three silos with a catwalk and conveyor feeding a packing hall, plus a refrigeration unit; (2) long hall with roof vents and cooling units, a tank farm with a pipe bridge and a parked reefer truck. All have loading docks with bumpers and canopies, and a white refrigerated bay.
- **Construction Yard:** gravel lot, depot shed with roll-up doors, office cabin, two parked crew trucks, brick pallets, a pipe stack, timber, a sand pile and a perimeter fence.
