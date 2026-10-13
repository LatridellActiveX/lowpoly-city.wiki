# Pollution, desirability and parks

All the numbers live in `src/sim/rules.ts`, and the calculation is in `src/sim/environment.ts`. It runs every tick.

## Pollution
| Source | Strength (next door) | Radius |
|---|---|---|
| Power plant | 5 | 5 tiles |
| Factory | 1.2 × level | 4 tiles |

Pollution fades linearly: `strength × (1 − distance / (radius + 1))`. Pollution from several sources adds up. Turbines, towers, homes and shops are clean.

## Desirability (homes only)
`desirability = 1 − 0.25 × pollution + park bonus`

| Desirability | Effect |
|---|---|
| below 0.2 | the home won't grow at all |
| 0.2 – 0.6 | it can't grow past level 1 |
| 1.5 or more | it grows twice as fast |

## Parks 🌳 (hotkey K)
A park costs $150 with $10/month upkeep. It gives +0.8 desirability next door, fading out over 3 tiles, and the bonus from several parks is capped at +1.5. The park model has a lawn, a gravel cross-path, two trees, a flower bed and a bench.

## Overlay
**☁️ Pollution** in the top bar tints tiles from yellow (light) through red to purple (heavy). Tiles helped by a park show green. The Inspect panel for a home shows its pollution and desirability, and says why it's stuck.

## Taxes
To go with these new trade-offs, PR 3 cut the tax base by a third (see [[Economy and budget]]).
