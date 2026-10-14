# Progression (PR 4)

Code: `src/sim/progression.ts`. `world.tier` stores the **highest** tier reached, so shrinking never re-locks anything.

| Tier | Population | Unlocks |
|---|---|---|
| Hamlet | 0 | roads, zones, coal plant, wind, water tower, pipes, parks |
| Village | 500 | 🛤️ Avenue, if not already open (V1.5: avenues unlock at 250 people) |
| Town | 2,000 | 🗺 Resources view, and factories on patches make raw goods |
| City | 10,000 | ☢️ Nuclear plant (2×2), ⛲ pump station, +25% export prices |
| Metropolis | 20,000 | 10% cheaper upkeep on all utilities |

- Reaching a tier shows a 🏆 notification and writes an entry in the Game Log. The top bar shows the tier name with a progress bar toward the next one.
- Locked tools are greyed out with a 🔒, and their tooltip says how many people you need. Trying to build with one shows "Locked".
- **Resources view:** patches are generated from the city seed and aren't saved. They are farmland (yellow), logging (green, matching the forests), quarry (grey, matching rocky ground) and oil (black, rare). The map centre and water are always clear.

## High-tier utilities (priced in proportion to output)
| | Output | Build | Upkeep/mo | Notes |
|---|---|---|---|---|
| Coal plant | 120 power | $4,000 | $250 | needs fuel trucks, pollutes |
| **Nuclear plant** | 600 power (5×) | $20,000 (5×) | $1,250 (5×) | **2×2 tiles**, no fuel, no pollution |
| Water tower | 800 water | $1,500 | $80 | 4 pump power |
| **Pump station** | 4,000 water (5×) | $7,500 (5×) | $400 (5×) | 1 tile, 20 pump power |

**2×2 placement:** the hovered tile is the top-left corner. All four tiles must be free, and the preview shows all four. The anchor tile holds the output and upkeep, and the other three point to it (`tile.part`). Bulldozing any of the four removes the whole plant.

PR 5: the Resources view, farms, food plants and the Construction Yard are available from the start (Hamlet). Lumber, stone and oil factories still need the Town tier.

## PR 6: farms are no longer an unlock
The Farm and Food Plant tools are gone. Both now grow on industrial zoning from the start, driven by food demand ([[Shipping]]). The Industry menu holds **Industry** zoning and the **Construction Yard**.


## Version 1.5 changes
- **1,000 people**: level-3 houses grow into medium density on their own.
- **Town (2,000 people)**: the oil power plant (8,000 power) and level-6 homes unlock.
- **5,000 people**: level-7 homes unlock.
- **City (10,000 people)**: nuclear power now makes 32,000.
