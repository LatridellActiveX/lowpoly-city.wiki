# Goods & shipping (PR 4)

Code: `src/sim/goods.ts`.

| Good | Made by |
|---|---|
| Manufactured goods | any factory |
| Food / Lumber / Stone / Oil | a factory on a farmland / logging / quarry / oil patch (from the 2,000-people tier on, see [[Progression]]) |
| Coal | never made locally, always imported |

Each shop sells one type, chosen by hash: 50% goods, 30% food, 20% lumber.

**Every tick:**
1. Operating factories produce `level × 0.12`, up to 48 units in stock. Operating shops sell `level × 0.06`.
2. A factory with a full load (**16 units** since PR 5, was 4) sends a truck to the **nearest shop that sells its good**, has fewer than 12 units (shops hold up to 40), and has no truck already on the way. If no shop needs it and the factory is nearly full, the load is **exported** through the highway: goods $240, food $180, lumber $220, stone $200, oil $320 per load, plus 25% at the City tier. Cargo only counts when the truck arrives.
3. An empty shop with no local supplier gets an **import** truck from the edge at most every 80 ticks. Merchants pay for these, so they're free for the city.
4. **Power plant fuel:** a plant burns 0.2 fuel per tick from a 100-unit bunker. Below 22 it orders a load worth 80: local oil if a factory has some, otherwise **imported coal** at $600, paid by the city. With an empty bunker a plant only makes **500** power instead of 2,000. The smokestack only smokes while the plant has fuel. A plant needs a road next to it to be refuelled.

**Why it matters:** shops with empty shelves pay **half tax**. Exports and coal appear in the budget under *Trade*. Empty shelves also lower commercial demand and raise industrial demand (see [[Zone demand|Zone-demand]]).

## Bigger loads (PR 5)

Each truck now carries **4× more** (a load is 16 units instead of 4). Shop and factory stock caps, export and coal prices, the fuel bunker and the import interval were all scaled ×4 to match. Production and sales rates are unchanged, so **goods throughput is the same** while delivery, export, import and fuel trucks are about **4× rarer**. In the test town, 273 truck trips dropped to 84 over the same run, and exported units stayed about the same (988 before, 912 after).

## Farms and food processing (PR 5)

- **Farms** are industrial lots painted with Industry ▸ 🌾 Farm, or any industrial lot on a farmland patch. They're available from the start. The barn and silo face the road, and the farm claims crop **fields** behind it: 2 at level 1, 4 at level 2, 6 at level 3, in a 2-wide strip up to 3 deep. Fields go on empty, unzoned or empty-industrial land. They're owned by the farm (`tile.farm = farmIndex + 1`) and can't be built on. Bulldozing a field leaves it fallow and the farm shrinks. Bulldozing the farm frees all its fields.
- Food output = `0.12 × 0.5 × (1 + fields)` per tick. Farms have 3 jobs per level and a quarter of a factory's pollution.
- **Food processing plants** (Industry ▸ 🥫 Food Plant) take food first: farms truck it to the nearest plant with room in its 48-unit hopper. A plant converts 0.15 × level per tick into **packaged food**. Grocers stock packaged food as well as raw food, and it exports for $420 a load (raw food: $180).

## PR 6: farms and food plants grow by themselves
There are no Farm or Food Plant buttons now. Zone ordinary **Industry**, and each new industrial building picks one of three kinds, weighted by what the city is short of:
- **Food demand:** one farm level per **180 residents**. When farm levels fall short, farms are favoured (weight 0.15 + 3 × shortfall, ×2.5 on a farmland patch). A farm also needs at least 16 free cells behind its barn for fields.
- **Packaged-food demand:** one food-plant level per **4 farm levels**. When processing falls short, food plants are favoured (0.1 + 3 × shortfall).
- **Factories** always weigh 1.

The pick uses the city's seeded RNG, so it is repeatable. Fields spread onto nearby industrial or unzoned cells. Farms and plants that were placed by hand in older saves keep working, and their old Farm / Food Plant cells still only grow those kinds.
