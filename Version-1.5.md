# Version 1.5

Version 1.5 is built on the `version-1.5` branch (no PR yet). This page lists what it changes and how each part works.

## In-game updates
- Every Vercel deploy writes `/version.json` with the build id, which is the commit plus the build time. It also records the app version, the save version and a **simulation compatibility number** (`src/sim/compat.ts`). The same values are baked into the game itself.
- While you play, the game checks `/version.json` every 5 minutes and when you come back to the window. It never uses a cached copy, and `vercel.json` sends no-cache headers for `index.html` and `version.json`.
- **Compatible update** (same compatibility number): *Update now* saves your city, reloads, and drops you straight back into it without the title screen.
- **Incompatible update**: *This update needs a new city*. You can *Export save* to download the save file, or *Start new city*.
- *Later* keeps playing the old version.
- If the old version tries to load a file the new deploy has removed, the prompt appears instead of a crash.
- **Developers:** bump `SIM_COMPAT` only when old saves really can't be migrated. Otherwise bump `SAVE_VERSION` and write a migration.

## Title screen
- **New Game**: an optional seed (a number or any word) and a map style: *Rivers & lakes* or *Dry land*.
- **Continue**: loads your autosave.
- **Load**: three save slots (you can copy the autosave into a slot) and *Import save file…*.
- **Settings**: opens the usual settings menu.
- **Version label**: shown at the bottom right, with an *Update available* badge when a newer deploy is out.
- **Backdrop**: a real demo town that slowly orbits, with a day/night cycle and traffic. It is never saved.

## Power tiers
| Plant | Power (≈ people) | Price | Unlocks |
|---|---|---|---|
| Coal | 2,000 | $4,000 + $250/mo | start |
| Oil (new) | 8,000 | $15,000 + $1,000/mo | Town (2,000 people) |
| Nuclear (2×2) | 32,000 | $60,000 + $3,000/mo | City (10,000 people) |

- Coal and oil plants both burn fuel delivered by truck.
- Plants in old saves load as coal.

## Parking
- **Surface lots** now fill a whole tile (16 cells, 16 spaces, $480) and serve buildings within 6 tiles. That's twice the old range.
- **Garages** serve buildings within 9 tiles (three times the old range) and charge drivers a fee. The fees appear in Budget ▸ *Garage fees*.
- **Grown garages**: around every shop, the game compares parking demand with supply. Demand counts the needs of nearby buildings, plus what their next level would need if parking is what's holding them back, plus drivers who gave up. If demand stays above **120 %** of supply for 4 checks in a row, a 3–5 deck garage grows on the nearest free Commercial tile next to a road.
- The **Parking overlay** shades every tile covered by a public lot or garage in pale blue. Inspect shows each lot's reach.

## Mixed use
- Commercial ▸ density **Mixed** zones a violet strip.
- Mixed-use blocks have a shop on the ground floor and flats above. Each one holds **10 residents and 1 business** (4 jobs).
- The residents count toward population and commute like everyone else.
- Mixed-use blocks grow when residential or commercial demand is strong.

## Residential levels
| Level | Building | Residents (example) | Needs |
|---|---|---|---|
| 1–3 | House | 5 / 10 / 20 | — |
| 4–5 | Medium density (townhouses, flats) | 40 / 55 – 70 / 110 | 1,000 people, desirability 1.2 |
| 6 | Taller medium building | ≈ 1.5× level 5 (apartments 165) | 2,000 people |
| 7 | Tallest medium building | ≈ 2.2× level 5 (apartments 240) | 5,000 people |

- After level 3, houses grow into medium-density buildings **on their own**. They merge with level-3 neighbours, and those cells become Residential · medium.
- Levels 6–7 add an underground parking deck for the extra flats.

## Right on red
- A car turns right on red only when its own route turns right at that junction.
- It must stop at the line for 1 second first. Then it goes only if the junction is empty, no car is entering from the green direction, and its exit lane has room.
- It works with both fixed and queue-based signals.
- In the stress test, 361 cars got through instead of 267, and the average red wait fell from 5.1 to 3.1 seconds.

## Graphics polish (1.5-a)
- A procedural grass texture on the ground and a fine grain texture on buildings.
- Extra props around industry.
- Both textures use fixed seeds, so they look the same on every reload and for every player.

## Roundabouts
- **Roads ▸ Roundabout** (key **H**), available from the start. It is a 2×2 block, $65 per tile ($260 in total). Click its top-left tile.
- It can go on empty land or over existing streets, so a crossroads can become a roundabout. It cannot go on water.
- Traffic goes round anticlockwise. Cars entering give way to cars already on the ring, and there are no signals.
- Roads, power poles and water mains join up on all four sides.
- The island in the middle has a lawn, a flower bed and a tree.
- If you bulldoze one tile, the other three turn back into normal streets.
- **Not included:** a two-lane ring on avenues. The ring is one lane, which keeps the 2×2 footprint and the cell grid unchanged.

## Four-lane avenues
- Avenues now have two lanes in each direction, all on the same tile, so maps, cells and saves are unchanged.
- Kerb lanes sit at 0.30 tiles from the centre line and inner lanes at 0.13.
- **Choosing a lane:** within two tiles of a junction, a car moves to the kerb lane to turn right and to the inner lane to turn left.
- **Lane changes (MOBIL):** cars change lane to overtake slower traffic. A change needs a gap of 0.45 behind and 0.3 ahead, and a car must wait 2.5 s between changes. The car slides across smoothly.
- **Unlock:** avenues unlock at **250 people** (peak population). You no longer need to reach the Village tier.
- The avenue upgrade tool works the same as before.

## Resource industries and goods chains
- **Industry on a resource patch** becomes the matching business from the start:
  - logging camp (logs)
  - oil rig (crude oil)
  - quarry (stone)
  - farm (food)
- **Other factories** pick a recipe based on what the city produces:

| Business | Takes in | Makes |
|---|---|---|
| Lumber mill | logs | lumber |
| Refinery | crude oil | fuel and plastics, alternating loads |
| Materials plant | lumber or stone | building materials |
| Furniture factory | lumber | furniture |
| Electronics plant | plastics, plus imported chips | electronics |
| Food plant | food | packaged food |

- **Where the goods go:**
  - Raw loads go to the nearest business that uses them.
  - Shops sell **finished** goods. Each shop is one of: general store, grocer, hardware (building materials), furniture, electronics, or gas station.
  - Building materials go to Construction Yards, and construction sites use them up.
  - Anything left over is exported.
- **Imports:** a business or shop with no local supplier imports what it needs at **1.5× the export price**. That cost counts against its profit. Imported building materials are paid by the city and appear in the budget as "Imported materials".
- In Inspect, an industrial building shows its role, what it makes, what it needs and how full its input store is.

## Economy: profit, land value and property tax
- **Land value** is worked out for every tile, on a scale of 0 to 3:
  - **Raises it:** being close to a road (more next to an avenue), power and water, nearby parks, nearby shops.
  - **Lowers it:** pollution and noise. Noise comes from avenues, rings, industry and power plants.
  - See it with the **💎 Land value** overlay.
- **Property tax:** each operating building pays 25 × land value × size × the property rate. The rate has its own slider in the budget panel (default 5%, maximum 15%) and also affects growth slightly. The separate R/C/I tax rates are unchanged.
- **Profit:** every shop and industrial building has a monthly profit:
  - profit = sales − inputs − wages − taxes
  - It is based on the goods it moved that month.
  - Wages are $4 per job.
  - Imports cost more.
- **Where to see it:**
  - **Inspect** shows land value, noise, property tax and last month's profit breakdown.
  - **Budget panel** shows a property-tax row, and a "Businesses" summary with the average profit and how many are losing money.
- Saves keep `propertyRate`. Profits rebuild after one month.

## Redevelopment
- **Building health** (0–1) is checked every month:
  - **Shops:** profit margin and whether the shelves have stock.
  - **Industry:** whether it has inputs, buyers and workers, plus its margin.
  - **Homes:** occupancy and desirability.
  - **All buildings:** land value, pollution, and access (road, power and water, with parking and traffic problems lowering it).
- **When it happens:** health below 30% for **3 months in a row**, or very negative demand for that zone (below −0.6) while health is under 60%.
- **What happens:**
  - The building is demolished and a **different** building of the same zone becomes a construction site, and crews come to build it.
  - Positive demand favours a bigger building, negative demand a smaller one.
  - At most **3** redevelopments are under construction at once.
- **Shops and garages:**
  - A struggling shop in an area that is short of parking can become a grown garage.
  - A grown garage that has been nearly empty (under 20% full) for 3 months, while shops are in demand, is torn down so a shop can grow there.
- Inspect shows each building's health and how long it has been struggling.

## Tests
`npm run test:v15` has checks for every stage, including lane changes, use of both lanes, ring direction and flow, chains, profit, land value and property tax, and health and redevelopment. The actuated-signals check in `test:cells` now adds up four seeded towns, because with more trucks on the road a single seed varied too much.
