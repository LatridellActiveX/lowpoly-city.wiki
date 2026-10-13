# Architecture

```
src/sim/     plain TypeScript: the city as data + rules (no Three.js, no DOM)
  random.ts      coordinate hashes + value noise (deterministic variety)
  terrain.ts     ground types + tree/rock scattering
  economy.ts     every balance number; costs, taxes, upkeep, ledgers
  types.ts       tile shape, tool ids, GRID_SIZE
  grid.ts        World class, (x,z) <-> index helpers
  rules.ts       balance numbers + canPlace/applyTool (single source of truth)
  networks.ts    power/water flood-fill, capacity vs demand, outages
  simulation.ts  the tick: networks -> growth; stats; tile status
  save.ts        localStorage JSON save/load (versioned)
src/render/  Three.js: reads the sim, never writes it
  camera.ts      orthographic isometric camera (pan/zoom/rotate)
  scene.ts       renderer, lights, terrain slab, tile<->world coords
  models.ts      low-poly models built from primitives, merged with vertex colours
  buildings.ts   45 zoned building designs + deterministic look picking
  nature.ts      tree/bush/rock models + ground colours
  instancing.ts  InstancePool: one InstancedMesh per model, rebuilt on change
  cityRenderer.ts tiles -> instances; overlays; blade/marker animation; previews
src/ui/      DOM + input
  tools.ts       toolbar definitions + drag shapes (point/line/area)
  input.ts       mouse/touch/keyboard, raycast picking
  hud.ts         top bar, toolbar, info panel, toasts
src/main.ts  wires layers, game loop, autosave
```

## Grid coordinates
Tile (x, z): x goes east and z goes south. We use z because y is "up" in Three.js. Tile (x, z) covers world (x..x+1, z..z+1), so its centre is (x+0.5, 0, z+0.5). Tiles live in a flat array at `z*64 + x`.

## Frame vs tick
The browser draws ~60 frames per second, but the city changes only on **ticks** (2 per second at 1×). Each frame adds elapsed time × speed to an accumulator and runs whole ticks. A tick recomputes the networks, then lets every serviced lot count toward growing. Because the simulation runs on fixed ticks, it behaves the same at any frame rate.

## Rendering with instancing
Each model (road, house, pole…) is a single InstancedMesh, drawn in one draw call no matter how many copies there are. When the sim's `version` changes, the renderer walks all 4,096 tiles and rewrites the instance matrices and colours. Spinning blades and bobbing warning gems are updated every frame.

## The camera
Orthographic, so tiles are the same size everywhere. Azimuth starts at 45° and steps by 90°. Elevation is atan(1/√2) ≈ 35.26° (true isometric). Zoom shrinks the visible box. Panning converts pixels to world units, and vertical drags are divided by sin(elevation) because the ground is tilted away from the viewer.

## Extending (M2/M3)
Traffic and the economy become new steps inside `Simulation.step()`, with their own data in `src/sim/`. The renderer gets new pools for cars and trucks. Bump `SAVE_VERSION` when the save format changes.
