# How utilities work

Power and water follow the same rules.

| | Power | Water |
|---|---|---|
| Sources | Power Plant (120), Wind Turbine (15) | Water Tower (80), **needs power to pump** |
| Conduits | Power lines | Pipes |
| Consumers | zoned buildings, water towers (4 each) | zoned buildings |

Demand per building level: Homes 2⚡ 2💧, Shops 3⚡ 1💧, Industry 6⚡ 3💧.

## Connections
1. A network starts at a source.
2. It spreads tile by tile through conduits (and through sources, so touching plants join up).
3. A building **next to** (N/E/S/W) a conduit or source is connected. Buildings **don't** pass power or water on to their neighbours, so each block needs a line and a pipe running past it.

Lines, pipes and roads can share a tile. A common layout is a road with a line and a pipe on the row behind each strip of lots.

## Flood-fill
A breadth-first search: put the source in a queue, take tiles out, and add unvisited conduit neighbours. When the queue is empty, everything visited is one network. Then repeat from any unvisited source.

## Capacity, demand, outages
Each network sums its capacity and its consumers' demand. Supply is handed out nearest-first, in the order the flood-fill reached each building. When it runs out, the remaining buildings are in **outage**. They're drawn grey with a warning gem (yellow = power, blue = water, grey = road) and stop counting residents and jobs. A lot only grows when its network has spare capacity for the extra demand.

## Overlays
**⚡ Power** and **💧 Water** colour every tile a network reaches: yellow or blue where it's served, red where it's connected but in outage.
