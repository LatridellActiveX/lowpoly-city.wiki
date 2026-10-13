# Controls

| Action | Mouse / keyboard | Touch |
|---|---|---|
| Use the selected tool | Left click / drag | One finger |
| Pan | Right or middle drag, WASD / arrow keys | Two fingers (one finger with Inspect) |
| Zoom | Mouse wheel, + / − | Pinch |
| Rotate 90° | Q / E | ⟲ ⟳ buttons |
| Pause / resume | Space | ⏸ |
| Back to Inspect | Esc | — |

## Tool hotkeys
I Inspect · R Road · 1 Homes · 2 Shops · 3 Industry · P Power Plant · N Wind · L Power Line · T Water Tower · O Pipe · X Bulldoze

## Drag shapes
- **Road / Power Line / Pipe:** an L-shaped path, along the longer direction first.
- **Zones / Bulldoze:** a filled rectangle.
- **Plant / Turbine / Tower:** a single tile.

Green tiles are valid and red tiles are blocked. Zones can be repainted over a different zone's empty lot.

## Saving
Save, Load and New are in the top right. The game also autosaves every 20 seconds and when you close or hide the tab.

## PR 3 changes
- **Desktop only.** Touch controls and the phone layout are gone. Windows narrower than 900 px, or touch-only devices, show a "Play on a computer" notice.
- **K** selects the Park tool. The top bar adds ☁️ Pollution (overlay) and 📈 Graphs.
- Hovering with a tool shows a cost tooltip. Hovering a building with Inspect explains its warning icon.
- Pipes are only visible with the Pipe tool or the Water overlay.

## PR 4
- **Middle mouse drag: orbit.** Left and right turn the view around the point you're looking at (free yaw, not just 90° steps). Up and down tilt it between about 22° and 65°. The browser's middle-click autoscroll is blocked on the map. Picking, the cost preview, drag-zoning and the floating icons all work at any angle, because picking is a ray against the ground plane and icons face the camera.
- Right drag still pans and the wheel still zooms. Q and E still rotate in 90° steps (added on top of any free orbit).
- New hotkeys: **V** Avenue, **U** Nuclear plant, **J** Pump station.
- **☰** at the top-left opens the menu with [[Settings]] and the [[Game log|Game-log]].
- Hovering the R, C and I bars at the bottom-left explains the demand (see [[Zone demand|Zone-demand]]).
