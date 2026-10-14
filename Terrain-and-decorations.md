# Terrain and decorations

## Ground
`groundType(x, z, seed)` in `src/sim/terrain.ts` mixes two octaves of seeded **value noise** (`src/sim/random.ts`) to pick one of four ground types: grass, meadow, dirt or rocky. A small extra noise term varies the grass shade from tile to tile. Ground isn't saved; it's recomputed from the seed, so it costs nothing in the save file.

## Decorations
Pine, oak and birch trees, bushes and rocks are chosen once when a city is founded:
- a "forest" noise field decides where woods cluster (pines in the densest parts)
- a per-tile hash decides whether this tile gets something, and what
- the centre of the map is kept a little clearer for your first town

Each one is stored as `tile.deco` (0 = none). The renderer gives it a hashed offset, rotation, size and tint. Dense forest tiles get a second, smaller tree.

## Building on them
Decorations never block placement. Building, zoning, roads, lines or pipes clear the decoration automatically for **$3**. Bulldozing a lone tree also costs $3.

## PR 5 smooth rivers
Water is now a single mesh (`buildWaterMesh`) instead of one square per tile. A smooth **water field** is 1 at the centre of a water tile and 0 at the centre of a dry one, with bilinear interpolation in between. The water surface is a fine grid (4 vertices per tile) built only near water. Wet vertices sit just above the ground and dry ones dip below it, so the ground cuts every shore triangle where the field reaches 0.5. The result is a shoreline that is interpolated and runs diagonally across corners, instead of stepping along tile edges. The sandy banks and riverbed in the ground colours use the same field, and the ground mesh resolution went from 2 to 4 vertices per tile so the banks curve too.

## Bridges (PR 5 rebuild)

Dragging a road or avenue across water builds a bridge (+$48 a tile). Bridges were rebuilt in PR 5 (`render/roads.ts`, the BRIDGES block):

- **Raised deck:** the asphalt sits at `BRIDGE_Y = 0.32`, well above the water surface (≈ 0.044). Under it are a concrete deck beam and steel I-girders running both ways, so straight spans, turns and junctions all look right.
- **Approach ramps:** the land road tile next to each bridge end becomes a sloped ramp. It rises from road height at the far edge to deck height at the bank, with rising sidewalks, parapets and a solid abutment wall.
- **Edges:** every bridge side without a road beyond it gets a sidewalk, a chamfered concrete parapet, posts with a steel hand rail and a fascia that covers the slab edge. Bridge ends stay open and carry on into the ramp.
- **Piers:** twin round columns with a cap beam and a pointed cutwater footing, placed on every other tile of a straight span and under every turn or junction tile.
- **Markings:** lane paint is lifted onto the deck (+0.004 above the asphalt), so it's visible and doesn't z-fight.
- **Vehicles:** `surfaceY()` gives the height of the driving surface at any point: road, deck or ramp slope. Cars and trucks use it every frame, so they climb the ramps, drive on the deck and pitch with the slope.

Known limits: a junction tile right at a bridge end gets a ramp that slopes toward the bridge, so cross traffic on that tile rides the slope. Power poles on ramp tiles stand at ground level.
