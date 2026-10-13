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
