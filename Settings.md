# Settings (PR 4)

Open the **☰ menu** at the top-left and choose **⚙️ Settings**. Changes apply immediately and are saved in `localStorage["lowpoly-city-settings"]`. That's separate from the city save, so they survive *New city*.

| Setting | Default | What it does |
|---|---|---|
| Max cars | 150 (0–300) | cap on cars on the map at once |
| Max trucks | 40 (0–80) | cap on delivery, fuel, import and export trucks |
| Sim update rate | 1 tick/s | 0.5, 1 or 2 ticks per second at 1×. Higher means growth and months go faster. It does **not** change the day length |
| Day/night cycle | on | off pins the sky at noon |

Code: `src/sim/settings.ts` holds the data and `src/ui/menu.ts` draws the panel.
