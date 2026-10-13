# How utilities work

Power and water follow the same rules.

| | Power | Water |
|---|---|---|
| Sources | Power Plant (120), Wind Turbine (15 × wind, see [[Wind]]) | Water Tower (80), **needs power to pump** |
| Conduits | **Roads** (automatic street lines) and power lines | Pipes |
| Consumers | zoned buildings, water towers (4 each) | zoned buildings |

Demand per building level: Homes 2⚡ 2💧, Shops 3⚡ 1💧, Industry 6⚡ 3💧.

## Connections
1. A network starts at a source.
2. It spreads tile by tile through conduits (and through sources, so touching plants join up).
3. A building **next to** (N/E/S/W) a conduit or source is connected. Buildings **don't** pass power or water on to their neighbours, so each block needs a line and a pipe running past it.

## Automatic street power lines (PR 3)
- **Every road carries power.** Laying a road also builds a street-side pole line along it. The cost is included in the road price: $12 per tile, which is $10 of asphalt plus a **$2 pole surcharge**. Connected roads form one power grid, so a plant or turbine next to any road powers the whole connected road network.
- **Poles stand on the curb in front of houses**, never behind them. On an east–west street the pole goes on the side that has buildings (south if both sides do), and north–south streets work the same way. Each pole is wooden with a crossarm, two glass insulators and braces, and two wires sag between poles.
- **Drop wires:** every powered building gets a thin wire from the nearest pole to its front wall. Buildings turn to face a road, so the wire comes in at the front.
- **Turbines and plants:** a wind turbine gets a small substation (gravel pad, low fence, transformer and insulator posts) in the corner facing the road, wired to the street pole line. Power plants get a wire too. In the simulation, any source next to a road or line is part of that grid.
- **Manual power-line tool:** use it to run lines across land with no road, for example out to a remote wind farm. It can't be placed on roads, because they already carry power. An off-road line keeps its pole in the middle of the tile, or leans toward a road if it touches one.
- Street lamps hang from every other road pole and light up at night (see [[Day and night]]).

## Pipes are hidden
Pipes are underground, so they're only drawn while the **Pipe tool** is selected or the **💧 Water overlay** is on. The rest of the time the map stays clean.

## Warning icons
A building that isn't operating floats an icon above it. ⚡ means no power, 💧 means no water, and a building missing both shows the two side by side. A grey gem means no road access. The icons are camera-facing instanced sprites (one draw call per icon type), and they're rebuilt whenever the networks change. With the Inspect tool, hovering the building shows a tooltip such as "⚡ No power · 💧 No water".

## Flood-fill
A breadth-first search: put the source in a queue, take tiles out, and add unvisited conduit neighbours. When the queue is empty, everything visited is one network. Then repeat from any unvisited source.

## Capacity, demand, outages
Each network sums its capacity and its consumers' demand. Supply is handed out nearest-first, in the order the flood-fill reached each building. When it runs out, the remaining buildings are in **outage**. They're drawn dimmed with a warning icon (see below) and stop counting residents and jobs. A lot only grows when its network has spare capacity for the extra demand.

## Overlays
**⚡ Power** and **💧 Water** colour every tile a network reaches: yellow or blue where it's served, red where it's connected but in outage.
