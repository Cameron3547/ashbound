# Ashbound — The Hollow Wilds

Version 0.2: single-player, desktop-first, original low-poly 3D survival game. All assets and game code are included in `index.html`; no external dependencies, accounts, or network requests are required.

## Play

Open `index.html` in a WebGL-capable browser with hardware acceleration enabled. For consistent browser save behaviour, serve the folder using a static server instead of opening a file directly:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`. For GitHub Pages, upload `index.html` to the root of a new repository and publish the main branch under Settings > Pages. No build step is required.

## Controls

- WASD: move relative to camera; click the world to capture the mouse, then move the mouse to look freely. The capture click does not attack.
- Shift: sprint; Space: dodge; left click or F: attack
- E: interact with nearest resource, structure, grave, water or altar
- 1–8: hotbar; Tab: inventory; C: crafting; B: building
- Q: eat; H: drink; R: block while carrying a shield; Escape: release mouse and open pause/save menu. Inventory, crafting and building menus also release the mouse; close the menu and click the world to capture again. Touch drag still works. If the browser denies pointer lock, right-drag and F attack remain available.

Collect loose resources first, craft basic tools, then build a shelter, workbench and storage chest. Gather wood with an axe and stone/ore with a pickaxe. Use the journal to track boss offerings and progression. Three biomes: Briarwood, Mirefen, Cinderreach. Red diamonds on the minimap mark altars; yellow dots mark dropped supplies and graves.

## Saves

Autosaves every 10 seconds, after major actions and on leaving the game. Browser storage is scoped to the site/origin. The save menu supports JSON export and import. Keep backups before switching devices, changing hosting origin or replacing a world. Saves are not cloud-synchronised. Local storage availability is browser-dependent.

## Current scope and testing

Prototype with procedural resource placement, four enemy types, three summoning bosses, weight/stack-limited inventory, crafting, placeable structures, chest transfer, death recovery, environmental hazards and day/night cycles. Low-poly graphics use an embedded WebGL renderer. JavaScript syntax and core gameplay functions (gathering, crafting, weight enforcement, chest transfer, summoning, death, save serialization) were tested using an isolated browser with mocked WebGL and storage. Actual GPU rendering, real browser-storage persistence and a complete end-to-end playthrough remain unverified because the test environment blocks navigation and WebGL. No multiplayer, cloud sync, audio or advanced building snapping yet.
