# Settings (PR 4)

Open the **☰ menu** at the top-left and choose **⚙️ Settings**. Changes apply immediately and are saved in `localStorage["lowpoly-city-settings"]`. That's separate from the city save, so they survive *New city*.

| Setting | Default | What it does |
|---|---|---|
| Max cars | 75 (0–300; was 150 before PR 5) | cap on cars on the map at once |
| Max trucks | 40 (0–80) | cap on delivery, fuel, import and export trucks |
| Sim update rate | 1 tick/s | 0.5, 1 or 2 ticks per second at 1×. Higher means growth and months go faster. It does **not** change the day length |
| Day/night cycle | on | off pins the sky at noon |

Code: `src/sim/settings.ts` holds the data and `src/ui/menu.ts` draws the panel.

## PR 5 additions
| Setting | Range | Default | What it does |
|---|---|---|---|
| 🔄 Camera rotation speed | 0.25–2× | 1× | Multiplies middle-drag orbit sensitivity. The base rate was halved in PR 5. |
| ✋ Camera pan speed | 0.25–2× | 1× | Multiplies drag panning and WASD/arrow panning. |
| 🏙 Detail | High / Low | High | **High** draws the detailed building and road models when you're zoomed in, and switches to the simple models when you zoom far out (camera zoom below 0.8). **Low** always uses the simple models, which is faster on slow PCs. |

These are stored in `localStorage` (`lowpoly-city-settings`) along with the other settings. Older saved settings get the defaults.

## 🔊 Sound (PR 6)
- **Master volume**, **UI sounds** and **Effects** sliders (0–100 %), plus **Mute all sound**.
- Saved in your browser (`lowpoly-city-audio`) apart from the save file. See [[Sound]].
