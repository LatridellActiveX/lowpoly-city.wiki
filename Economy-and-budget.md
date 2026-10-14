# Economy and budget

All the balance numbers are in `src/sim/economy.ts`.

| | Value |
|---|---|
| Starting cash | $50,000 |
| Road (incl. $2 street power poles) / Power line / Pipe | $12 / $5 / $5 per tile |
| Park | $150, upkeep $10/month |
| Zone: Homes / Shops / Industry | $20 / $25 / $30 per tile |
| Power plant / Wind turbine / Water tower | $4,000 / $600 / $1,500 |
| Clearing a tree, bush or rock | $3 |
| Bulldoze refund | 25% of what was removed |
| Monthly upkeep | plant $250 · turbine $30 · tower $80 |
| Month length | 30 ticks (15 s at 1×) |
| Tax base per level (at 100%) | homes $200 · shops $300 · industry $400 (cut by a third in PR 3; PR 2's numbers were too generous) |
| Tax rate | 0–20% per zone, default 9% |

**Monthly tax** = base × level × occupancy × rate. Occupancy is 1 if the building has road, power and water, and 0 if not. At 9%, a level-1 house pays $27 a month and a level-3 factory pays $162.

**Growth vs. tax:** growth speed = 1.3 − 0.3 × (rate ÷ 9%). That's 100% at 9%, 130% at 0% and about 63% at 20%.

**Going broke:** cash can go negative. When it does, you can't build anything new, but you can still bulldoze. Drags are paid tile by tile, so a road you can only half afford gets built halfway.

## Budget panel (💰 Budget)
- Taxes per zone and upkeep per building type, **projected** for this month and **actual** for last month
- Construction spending and bulldoze refunds
- Net per month
- Tax sliders, plus each zone's growth speed

Tools you can't afford are greyed out. While you hover a placement you can't afford, the cursor shows "not allowed", the preview turns red, and the hint line shows the price.

## PR 4 changes
- New costs: Avenue $24/tile, bridge +$48/tile, nuclear plant $20,000 (+$1,250/mo), pump station $7,500 (+$400/mo).
- **Trade** section in the budget: export income and imported coal (see [[Shipping]]).
- Shops with empty shelves pay half tax. Growth is scaled by [[Zone demand|Zone-demand]].

## PR 5 rebalance
**Power** is sized so each source runs a typical town at about 85% load. A typical town uses about 0.8–0.9 power per resident once its shops and factories are included.

| Source | Output | People served | Cost | Upkeep |
|---|---|---|---|---|
| Wind turbine | 800 × wind | ~400 at average wind (0.5); up to ~800 at full wind; 0 when calm | $1,500 | $60/mo |
| Coal/oil plant | 2,000 (500 without fuel) | ~2,000 | $4,000 | $250/mo |
| Nuclear (2×2) | 8,000 | ~8,000 | $20,000 | $1,250/mo |

Checked in the sim: 400 people on one turbine at wind 0.5 run at 85% load (337/396), 2,000 people on one coal plant at 83% (1,664/2,000), and 8,000 people on one nuclear plant at 83% (6,620/8,000).

**Water** pricing was updated after PR 4 raised tower capacity tenfold. The water tower now costs $4,000 + $200/mo (was $1,500 + $80). The pump station keeps the same ratio with a 20% bulk discount, at $16,000 + $850/mo (was $7,500 + $400).

Taxes, power and water are all per resident (homes pay `TAX_BASE × residents/5 × rate`), so the power targets above still hold with the new 5/10/20/40/70 table. Re-checked: one water tower serves 1,000 people at 72% load (574/800), one turbine serves 400 people at 85%, one coal plant serves 2,000 at 83%, and one nuclear plant serves 8,000 at 83%.

## PR 6 prices
Road $17 per tile (was $12, now includes the $5 water main). Avenue $29. Upgrading street to avenue $12. Bridge +$48. Parking lot $120 (4 spaces). Parking garage $1,600 (40 spaces).
