# Sound (PR 6)

Every sound is **synthesised live** with the Web Audio API (`src/audio/sound.ts`): oscillators and filtered noise shaped by envelopes. No audio files, so nothing to license or download.

| Event | Sound |
|---|---|
| Button click / hover | soft click / tiny tick |
| Flyout or panel open / close | rising / falling pop |
| Tool selected | short blip |
| Road / avenue | asphalt thud |
| Power line | zap + crackle |
| Water pipe | clunk + gurgle |
| Zoning | paint swish |
| Parking lot / garage | two-note beep |
| Other buildings placed, new construction site | low thump |
| Construction finished | three-note chime |
| Level-up | sparkle arpeggio |
| Bulldoze | crumble |
| Can't place / can't afford | buzz |
| Notification | ding |

Each sound has a minimum gap between plays (drag placement doesn't stack sounds) and a ±6 % random pitch wobble. The audio context starts on your first click or key press (browser autoplay rules).

Volume controls are under [[Settings]].
