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

## PR 5
- **Grouped toolbar.** Roads, Power and Water each have a single toolbar button. Clicking it opens a menu that lists every tool in the group with its icon, price, hotkey and a 🔒 badge showing the population needed to unlock it. Clicking the button also selects the last tool you used from that group, and the button shows that tool's icon.
  - 🛣️ **Roads:** 1 Road · 2 Avenue · 3 Bridge. Bridges are built automatically when a road crosses water, so choosing Bridge selects the Road tool.
  - ⚡ **Power:** 1 Power Line · 2 Coal/Oil Plant · 3 Wind · 4 Nuclear
  - 💧 **Water:** 1 Pipe · 2 Water Tower · 3 Large Water Tower (V1.5b) · 4 Pump Station
- **Number keys inside a menu:** while a group menu is open, 1–4 pick from that menu. When no menu is open, 1, 2 and 3 still select Homes, Shops and Industry. Esc or clicking elsewhere closes the menu.
- The letter hotkeys still work (R, V, L, P, N, U, O, T, J).
- **Camera:** the middle-drag orbit is now half as sensitive as in PR 4. ☰ → Settings has **Camera rotation speed** and **Camera pan speed** sliders (0.25×–2×, default 1×). Changes apply immediately and are saved.
- On screens narrower than 1500 px, the top bar shows icons only for the overlay, Budget and Graphs buttons so it fits on one row at 1366 px. Hover a button to see its name.

- 🏭 **Industry (PR 5 flyout):** 1 Industrial zone · 2 Farm (F) · 3 Food Plant (G) · 4 Construction Yard (Y).
- **Inspect (PR 5):** homes show Residents now/capacity, and shops and factories show Workers. Every zoned building lists **Next level** requirement bars, computed by `Simulation.requirements()` from the same checks the growth code uses. Met bars are green, the main blocker is red with a hint, and a fully grown building shows "Max level".

## PR 6
- With the Avenue tool, dragging over existing streets upgrades them.
- WASD panning no longer gets stuck after alt-tab, menus or sliders. Held keys are cleared when the window loses focus, and controls give focus back to the map after use.
- Zone tools show a density and depth bar above the toolbar.
