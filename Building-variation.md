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
