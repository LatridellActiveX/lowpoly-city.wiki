# Graphs, cost preview and notifications

## 📈 Graphs
`Simulation.history` is a ring buffer that takes one snapshot every 20 ticks (10 s at 1×) and keeps at most 500, dropping the oldest. It's **session-only** and isn't saved. The panel draws three canvas line charts: population and jobs, power demand vs capacity (dashed), and water demand vs capacity. Hovering shows the values at that point in time.

## Cost preview
Hovering with a building tool shows a tooltip by the cursor with the price **before you click**. The selection gets a green outline (valid and affordable) or a red one (not allowed or not enough money).

## Drag-rectangle zoning
Dragging a zone (or bulldoze) rectangle shows its size, how many tiles are valid and the total, for example `4×3 · 12 tiles · $240`. Bulldoze shows the refund.

## Notifications
Toasts stack in the top-right. They're edge-triggered, so you get one message when something changes:
- ⚡ or 💧 shortage started, and restored
- 💵 cash dropped under $1,000, and 💸 the city went into debt
- 🎉 population milestones: 100, 250, 500, 1,000, 2,500, 5,000 and 10,000
