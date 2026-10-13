# Traffic (PR 4)

Code: `src/sim/traffic.ts` (simulation), `src/render/vehicles.ts` (models and lane maths).

## Trips
Vehicles live for one trip and are removed when they arrive. They aren't saved.
- **Move-ins:** when a home finishes a construction stage, a car drives in from the **highway connection** at the map edge.
- **Commuters:** the city aims for about one car per 6 residents on the road, capped by *Settings → Max cars* (default 150). Up to 3 trips start per tick, between a random home and a workplace in either direction, and about 15% go to or from the edge.
- **Trucks:** these come from the goods system (see [[Shipping]]). They're capped by *Max trucks* (default 40).

Random picks are hashed from (tick, slot, city seed), so a city behaves the same way every time.

## A* pathfinding
Routes only run along road tiles. A* expands the tile with the smallest `f = g + h`. Here `g` is the cost so far: 1 per street tile and 0.6 per avenue tile. `h` is the Manhattan distance × 0.6, which never over-estimates, so the route found is always the cheapest. This means drivers prefer avenues when they're not much longer.

## Movement, lanes and lights
- Each vehicle has a segment (`path[seg] → path[seg+1]`) and a progress value `t` from 0 to 1. Speed is 1.5 tiles/s for cars and 1.1 for trucks, ×1.6 on avenues.
- **Following:** vehicles are grouped by lane (tile + direction). A car keeps a 0.42-tile gap to the one ahead, including across the tile boundary.
- **Traffic lights:** any road tile with 3 or more road neighbours is an intersection. The 10 s cycle runs north-south green 4.4 s, all red, east-west green 4.4 s, all red. The last second of green shows amber, and each junction gets its own offset. A vehicle facing red stops at 62% of the tile before the junction.
- **Gridlock:** a vehicle stuck for 25 s is removed. If it was carrying a delivery, the delivery still counts.
- **Rendering:** cars drive on the right, 0.17 tiles from the centre line. Over the last 40% of a tile, the offset and heading blend into the next segment's, so cars swing round corners. Positions are rebuilt every frame from instanced cars, truck cabs and cargo boxes.

## Driveways
Every home has a driveway, and small level-1 houses also get a garage. About half of factories get a loading apron.
