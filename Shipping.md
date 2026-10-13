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
