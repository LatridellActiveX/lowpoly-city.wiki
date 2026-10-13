# Version 2 Features — Proposals

Ideas parked for version 2. Not part of PR 3.

---

## Media and Internet (Cable + Broadband)

**Goal:** A third utility network that is optional for basic growth but needed
for higher building levels, so a modern city has to invest in infrastructure.

**Design:**
- **Cable lines**: a new network type laid along roads (shares the road-side
  pole with power lines visually; a second, lower wire). Flood-filled like
  power and water.
- **Media hub / telecom exchange**: a new utility building that supplies a
  number of connections (like a water tower supplies water).
- **Cell / broadband tower**: wireless coverage in a radius, cheaper to lay
  out but lower capacity, so it suits sparse areas.
- Houses and shops get a `connected` flag. Without internet:
  residential caps at level 2 and commercial at level 2; offices (future zone)
  can't grow at all.
- Connected buildings pay a small subscription that shows as its own income
  line in the budget panel ("Media & Internet").
- Info panel shows cable/internet status alongside power and water.
- Overlay mode: internet coverage map.

**Code touches:**
- `sim/types.ts`: `StructureType` `'cable' | 'mediaHub' | 'cellTower'`.
- `sim/networks.ts`: third flood-fill pass plus radius coverage for towers.
- `sim/economy.ts`: costs, upkeep, subscription income.
- `render/models.ts`: hub building, lattice tower, cable wire on poles.
- `sim/save.ts`: new save version with migration defaulting to unconnected.

**Acceptance:**
- Level-3 homes require internet; disconnecting a block stalls upgrades.
- Budget shows subscription income; overlay shows coverage gaps.
