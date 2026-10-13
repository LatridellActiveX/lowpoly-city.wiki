# Day and night

This is purely visual (`src/render/dayNight.ts`). The simulation never reads it.

- `timeOfDay = ((tick + subTick) / 240) mod 1`. A day lasts 240 ticks, which is 2 minutes at 1×. Because it's derived from the tick, **pausing freezes the sky**, and 2× and 3× speed make days go faster.
- A keyframe table (midnight, dawn, morning, noon, dusk) holds the sky colour, sun colour and intensity, and fill-light intensity, and each frame lerps between the two keyframes around the current time. Dawn and dusk are warm orange. At night the sun becomes a dim blue moonlight. The sun also moves across the sky, so shadows change.
- **Lit windows:** every window or glass part of a building design also has a copy in a fourth "lights" bucket, drawn with an additive glow material. Its opacity follows the night factor. About 80% of homes and 90% of shops and factories have their lights on (chosen by hash), and buildings that aren't operating stay dark.
- **Street lamps** hang from every other curb pole, each with a glowing bulb and a soft pool of light on the road.
- The HUD clock shows the time (🕒 HH:MM).

## PR 4 changes
- A full day is now **1 hour of real time at 1×**: 30 minutes of daylight and 30 of night. It runs on the game clock `world.clock` (`timeOfDay = clock/3600 + 0.3`), not on ticks, so the tick-rate setting doesn't change it. The clock is saved.
- 1× is slower overall: the default is 1 tick per second instead of 2, so a month is 30 s.
- Nights are brighter (stronger moonlight).
- **Window lights vary by building:** each one gets a warm, white or TV-blue tint and its own "bedtime". Homes switch off between 22:00 and 05:00, shops close between 21:00 and 23:30, and factories run night shifts.
- Street lamps glow with a camera-facing soft halo. The flat discs on the road are gone.
- You can turn the cycle off in [[Settings]].
