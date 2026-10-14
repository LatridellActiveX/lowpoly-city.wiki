# Traffic (PR 4)

Code: `src/sim/traffic.ts` (simulation), `src/render/vehicles.ts` (models and lane maths).

## Trips
Vehicles live for one trip and are removed when they arrive. They aren't saved.
- **Move-ins:** when a home finishes a construction stage, a car drives in from the **highway connection** at the map edge.
- **Commuters:** the city aims for about one car per **12** residents on the road (6 before PR 5, so half as many cars), capped by *Settings → Max cars* (default **75**). The rush-hour curve below is unchanged. Up to 3 trips start per tick, between a random home and a workplace in either direction, and about 15% go to or from the edge.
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

## PR 5: junctions, variable drivers and rush hour

### Junction occupancy (no more cars driving through each other)
A vehicle **holds** an intersection while it's inside it. That covers the last part of the segment into the junction (past the stop line, `t > STOP_T`) and the first half of the segment out. Another vehicle can only cross its stop line if every vehicle holding the junction is going the same way or the exact opposite way, because those lanes never cross. Crossing and turning traffic waits at the stop line and queues behind it. A vehicle claims the junction as soon as it crosses the stop line within the same update, so two cars can't enter together in one frame. The 25-second gridlock give-up still applies.

### Per-driver traits (seeded, deterministic)
`traitsFor(id, kind, seed)` hashes the vehicle id with the city seed. Running the same city again gives the same traffic, because nothing uses `Math.random`.

| Trait | Cars | Trucks |
|---|---|---|
| Cruise speed multiplier | 0.8–1.2 (±20%) | the car value × 0.75 |
| Following gap (tiles) | 0.36–0.52 | 0.50–0.66 |
| Acceleration (tiles/s²) | 1.2–2.0 | 0.68–1.13 |
| Braking (tiles/s²) | 2.6–3.8 | 1.8–2.6 |
| Reaction delay at green | 0.2–1.1 s | 0.2–1.1 s |
| Lane wobble | ±0.025 tiles sideways | ±0.025 tiles sideways |

Each vehicle now has a real speed `v`. It speeds up at its own acceleration rate toward its cruise speed. It also caps its speed so that it could still stop before whatever is limiting it (the car ahead, a red light, a busy junction), using `v = √(2·brake·distance)`. When a light turns green, each driver waits its own reaction delay before pulling away, so a queue moves off one car at a time instead of all at once.

**Random slowdowns:** at any moment about 1 vehicle in 20 is in an 8-second window where it drives at half its cruise speed. Think of a distracted driver or someone looking for parking. Which vehicles slow down is decided by a hash of the vehicle id and the 8-second window, so it's deterministic too.

### Time-of-day volume
The number of commuter cars the city aims for is the old target, `population ÷ COMMUTE_PEOPLE` (still capped by Settings → Max cars), multiplied by `rushFactor(timeOfDay)`:
- about **1.0** at the morning rush (around 08:00) and the evening rush (around 17:30)
- about **0.55** around midday
- about **0.12–0.15** in the middle of the night

`timeOfDay`, `DAY_SECONDS` and `DAY_START` now live in `sim/traffic.ts`. The day/night renderer re-exports them, so the sky and the traffic always agree.

### Moving in on arrival
A home that finishes a construction stage sets `movingIn`. Its newest residents aren't counted in the population until their car arrives from the highway. If no route exists, they move in immediately.

### Not saved
Vehicles that are on the road when you save are **not saved**. When you load, deliveries that were in flight are re-sent later by the factories, and families that were still driving in move in immediately, because `movingIn` is cleared on load.

### Smooth driving (PR 5)
- **Fixed sub-steps:** `Traffic.update` breaks each frame into steps of at most 1/30 game-second, so motion stays smooth and stable at 3× speed or after a slow frame. The sim advances every frame (not only on ticks), so the renderer always draws the current positions and there's nothing to interpolate.
- **IDM car-following:** the Intelligent Driver Model, `a = A·[1 − (v/v0)⁴ − (s*/s)²]` with `s* = s0 + v·T + v·Δv/(2√(A·B))`. It gives smooth S-shaped acceleration, braking that starts early and gently, and queues that pull away one car at a time. Stop lines and blocked junctions count as obstacles that aren't moving. A hard limit on position underneath the model guarantees cars never overlap.
- **Bézier lane paths:** each tile is crossed along a cubic Bézier curve that runs from the middle of the entry edge to the middle of the exit edge, offset into the right-hand lane in both directions. Going straight gives a straight line. Turns are smooth quarter-curves, with right turns tighter than left turns. Dead ends get a hairpin U-turn. Neighbouring tiles share their end points and headings, so a route is one continuous curve. The heading is taken from the curve's derivative. The lane offset blends from 0.17 on streets to 0.24 on avenues, so turning onto an avenue drifts into the wider lane.
- **Body motion:** cars roll outward in proportion to speed² × curvature (at most about 7°) and pitch forward under braking and back under acceleration (at most about 4°).
- **Wheels** are a separate instanced mesh with a visible hub bar. They spin by distance travelled ÷ radius.
- **Lights:** tail lights glow dim red at night and bright red whenever a car brakes or waits at a stop line. Headlights add a soft warm glow in front of the car at night.
- **Two-tone cars:** every car has a seeded roof colour drawn on a separate instanced roof panel: 35% match the body, 25% are white, 20% black and 20% come from a varied palette.
- **Cost:** for each vehicle, two Bézier evaluations plus 4–6 wheel instances per frame. Everything is still instanced, at about 10 draw calls for all vehicles.

### Traffic signals (PR 5)
Each junction has two dark poles, on its north-west and south-east corners. Each pole has a mast arm reaching over the road with a signal head for north–south traffic, plus a head mounted on the pole for east–west traffic. A head has a housing, a back plate and three hooded lamps: red, amber and green. Only the active lamp is lit, following `lightState()`, and the other lamps are drawn at about 12% brightness. At night, a small halo in the lamp's colour glows around each lit lamp.

### Stop lines (PR 5)
Each road or avenue tile next to a junction has a white stop line painted across its approaching lane, just behind the junction's crosswalk. The stop lines are instanced decals whose top sits above the asphalt and the other paint, so nothing z-fights. Cars stop with their front bumper on the line: `STOP_T = 0.455 − CAR_LEN/2 − 0.01`. A car also won't enter a junction unless the lane it will leave by has room (**don't block the box**). This prevents gridlock where turning cars sit inside a junction waiting for a queue that is itself waiting on them.

## Traffic signals (PR 5 fix)
A signalled junction gets **one pole per approach**: 3 at a T-junction, 4 at a crossroads. Each pole stands on the near-right corner for traffic entering from that side. Its mast arm reaches over that approach's lane, and its single head faces the oncoming drivers. North and south approaches show the `ns` phase, east and west show `ew`, which is the same axis test cars use to stop at red (`lightState`).

## PR 6
- **Smart traffic lights:** they count the cars queued on each approach and give green to the longest queue. Green lasts at least 5 s and at most 30 s, and stays on while cars keep arriving. No waiting approach goes more than 20 s without a green. Amber (1 s) and all-red (0.8 s) clearance are kept. This works at T and 4-way junctions. In the stress test, average red-light wait fell from 27.5 s to 6.8 s and 40 % more cars got through, with a slightly higher give-up rate (1.8 % vs 0.5 %).
- **Avenue upgrade:** drag the Avenue tool over a street to convert it in place. You pay only the difference ($12 per tile). Bridges upgrade with no extra bridge charge.
- **Parking:** cars park in real spaces at homes, shops and public lots. See [[Construction]] and the Parking overlay.

## V1.5b: right-on-red fixes
* **Clear exit lane:** a car turning right on red now needs its exit lane completely clear, with no car in the first 90% of it. Before, a lane that was merely moving was enough, which pushed extra cars into congested streets.
* **Corner only:** while a right-on-red car is in the junction, green traffic yields to it only if both cars are leaving by the same exit. It used to block every green car.
* **Result:** the v15 stress test over 14 runs went from about 7% fewer completed trips with right-on-red to 5% more (3,805 trips without right-on-red, 4,000 with). The throughput check in the test is back.
