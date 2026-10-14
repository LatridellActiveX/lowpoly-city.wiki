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

## Wind direction (PR 5)
`world.windDir` is the heading the wind blows FROM, in radians (vector (sin d, cos d) in map x/z). It never jumps. Its turn rate does a tiny seeded random walk, capped at 0.0006 rad (~0.03°) per tick, which is a few degrees per in-game hour. A full swing round the compass takes hours of real play at 1×.

Turbine nacelles and rotors yaw to face into the wind, eased at only ~0.6–1° per second. Each turbine has its own rate, so they don't move in unison. The HUD wind gauge shows an arrow pointing where the wind blows to (up = map north) and "from N/NE/…". The direction is saved as `windDir` and `windDirVel`. Saves from before v5 get the seeded default heading.
