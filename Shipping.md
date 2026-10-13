# Goods & shipping (PR 4)

Code: `src/sim/goods.ts`.

| Good | Made by |
|---|---|
| Manufactured goods | any factory |
| Food / Lumber / Stone / Oil | a factory on a farmland / logging / quarry / oil patch (from the 2,000-people tier on, see [[Progression]]) |
| Coal | never made locally, always imported |

Each shop sells one type, chosen by hash: 50% goods, 30% food, 20% lumber.

**Every tick:**
1. Operating factories produce `level × 0.12`, up to 12 units in stock. Operating shops sell `level × 0.06`.
2. A factory with a full load (4 units) sends a truck to the **nearest shop that sells its good**, has fewer than 3 units, and has no truck already on the way. If no shop needs it and the factory is nearly full, the load is **exported** through the highway: goods $60, food $45, lumber $55, stone $50, oil $80 per load, plus 25% at the City tier. Cargo only counts when the truck arrives.
3. An empty shop with no local supplier gets an **import** truck from the edge at most every 20 ticks. Merchants pay for these, so they're free for the city.
4. **Power plant fuel:** a plant burns 0.2 fuel per tick from a 40-unit bunker. Below 22 it orders a load worth 20: local oil if a factory has some, otherwise **imported coal** at $150, paid by the city. With an empty bunker a plant only makes **30** power instead of 120. The smokestack only smokes while the plant has fuel. A plant needs a road next to it to be refuelled.

**Why it matters:** shops with empty shelves pay **half tax**. Exports and coal appear in the budget under *Trade*. Empty shelves also lower commercial demand and raise industrial demand (see [[Zone demand|Zone-demand]]).
