# Save format

Saves go to `localStorage["lowpoly-city-save"]` as JSON (`src/sim/save.ts`). The game autosaves every 20 s and when the tab is hidden or closed.

```jsonc
{
  "version": 2,
  "size": 64,
  "tick": 1234,               // months = tick / 30
  "seed": 482913,             // terrain + building looks
  "cash": 41250,
  "taxRates": { "residential": 0.09, "commercial": 0.09, "industrial": 0.09 },
  "ledger": { ... },          // month in progress
  "lastLedger": { ... },      // last finished month (or null)
  "tiles": [                  // 4096 tiles, index = z*64 + x
    { "road": false, "powerLine": true, "waterPipe": false,
      "zone": "residential", "structure": "building", "level": 2,
      "happyTicks": 3, "variant": 0, "deco": 0 }
  ]
}
```

## Migrations
- **v1 → v2** (milestone 1 saves): cash is set to $50,000, taxes get the defaults, a seed is picked, and trees and rocks are scattered **only on completely empty tiles**, so nothing you built moves.
- Each saved tile is merged over a default tile, so fields added later get sensible defaults.

When a later milestone changes the format, it bumps `SAVE_VERSION` and adds a step to `loadWorld`.
