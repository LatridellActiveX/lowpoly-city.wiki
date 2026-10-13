# Wind

Since PR 3 a wind turbine makes **`round(15 × wind)`** power. `wind` is one global value between 0 and 1 (`src/sim/wind.ts`):

```
wind = clamp(0.5 + drift + 0.25 · sin(2π · tick / 480), 0, 1)
drift = clamp(drift · 0.985 + (hash − 0.5) · 0.05, −0.35, 0.35)   // every tick
```

- The **sine** gives long calm and gusty spells (one cycle every 480 ticks, about 4 minutes at 1×).
- The **drift** is a mean-reverting random walk. Its "random" step is a hash of the tick and the city seed, so the same city always gets the same weather.
- The average wind is about 0.5, so a turbine averages around 7–8 power. A city that runs only on turbines browns out in calm spells. Power plants aren't affected.
- The **HUD** shows a 🌬️ gauge (Calm, Light, Breezy or Gusty). Its tooltip and the turbine info panel show the current output. Blades spin faster in stronger wind.
- Saved in v3 saves (`wind`, `windDrift`).
