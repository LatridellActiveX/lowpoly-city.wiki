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
