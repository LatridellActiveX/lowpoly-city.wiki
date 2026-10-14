# Save format

Saves go to `localStorage["lowpoly-city-save"]` as JSON (`src/sim/save.ts`). The game autosaves every 20 s and when the tab is hidden or closed.

```jsonc
{
  "version": 3,
  "size": 64,
  "tick": 1234,               // months = tick / 30
  "seed": 482913,             // terrain + building looks
  "cash": 41250,
  "taxRates": { "residential": 0.09, "commercial": 0.09, "industrial": 0.09 },
  "ledger": { ... },          // month in progress
  "lastLedger": { ... },      // last finished month (or null)
  "wind": 0.62,               // v3: current wind 0..1
  "windDrift": 0.08,          // v3: random-walk part of the wind
  "tiles": [                  // 4096 tiles, index = z*64 + x
    { "road": false, "powerLine": true, "waterPipe": false,
      "zone": "residential", "structure": "building", "level": 2,
      "happyTicks": 3, "variant": 0, "deco": 0 }
  ]
}
```

## Migrations
- **v1 → v2** (milestone 1 saves): cash is set to $50,000, taxes get the defaults, a seed is picked, and trees and rocks are scattered **only on completely empty tiles**, so nothing you built moves.
- **v1/v2 → v3** (PR 3): wind starts at 0.5 with no drift. Ledgers are merged section by section, so the new park upkeep line defaults to $0.
- Auto street power lines need **no** migration: roads in old saves simply start carrying power when loaded.
- Each saved tile is merged over a default tile, so fields added later get sensible defaults.

When a later milestone changes the format, it bumps `SAVE_VERSION` and adds a step to `loadWorld`.

## v4 (PR 4)
New tile fields are `water`, `edge`, `roadType`, `construct`, `stock` and `part`. New world fields are `clock` and `tier`.

**Migrating v1–v3:** a river or lake is generated **only on empty tiles**, the highway stub is laid at the first free edge spot, and existing power plants get a full fuel bunker. Settings are stored separately (see [[Settings]]). Vehicles, deliveries in flight, resource patches and demand are not saved.

## v5 (PR 5)
New tile fields: `kind` (0 factory, 1 farm, 2 food plant), `farm` (field owner + 1, or negative for fallow), `input` (food plant hopper) and `crew` (construction crew on site). New world fields: `windDir` and `windDirVel`. Migrating from v4: missing tile fields get their defaults, sites that were already under construction get `crew = true`, and the wind heading is seeded.


## v7 (Version 1.5)
- Each public parking lot gains `garage` (a multi-storey garage or a surface lot), `decks` (3–5) and `grown` (whether shop parking demand grew it rather than the player placing it).
  - When v6 saves load, size-4 lots become 3-deck garages with 40 spaces.
  - Size-2 lots stay surface lots with 4 spaces.
- The ledger gains `trade.parking` for garage fees.
- Oil power plants are `powerPlant` tiles with `kind = 1`. Older plants have `kind = 0` and load as coal.
- Mixed-use zoning uses zone code 10.
- `/version.json` also carries `simCompat`. A different number means old saves can't continue (see [[Version 1.5|Version-1.5]]).
