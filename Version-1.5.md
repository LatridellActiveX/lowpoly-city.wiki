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

## Not in 1.5 yet
- 2×2 roundabouts
- True four-lane avenues
- Industry that matches its resource patch, and longer goods chains
- Per-building profit, land value and separate tax rates for each zone
- Health-based redevelopment
