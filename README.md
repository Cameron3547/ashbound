# Ashbound — The Hollow Wilds

## v0.3 — Beyond the Veil

Original, desktop-first, single-player 3D wilderness survival game. [Play on GitHub Pages](https://cameron3547.github.io/ashbound/). No external dependencies or build step.

### The expanded wilderness

- 450 × 450 metre playable world (previously 146 × 146), with six regions: Briarwood, Mirefen, Cinderreach, Whitewind, Golden Reach and Hollow Expanse.
- Twelve named exploration sites with one-time supply caches, a local minimap and a world atlas.
- Five summonable guardians, including the Pale Sovereign and Hollow Sun. New threats: ice stalkers, hollow sentinels and elk.
- Silver, frost crystals, wild roots, sunleaf, tempered steel, hunter stew, frostweave cloak, silver halberd and dawnforged blade.
- Stone wells provide clean water, gardens produce roots once per game day, and watchtowers help track exploration. Earlier structures, tools, weight limits and survival mechanics remain.
- Chunked terrain rendering, regional terrain palettes and hills, new landmark models and visible boss attack-radius markers.

### Controls

- WASD: camera-relative movement; click the world to capture the mouse, then move to look freely. The capture click does not attack.
- Shift: sprint; Space: dodge; left click or F: attack.
- E: interact; 1–8: hotbar; Tab: inventory; C: crafting; B: building; M: world atlas.
- Q: eat; H: drink; R: block while carrying a shield; Escape: release mouse and pause/save. Menus release the mouse; click back into the world to recapture. Right-drag remains a fallback if pointer lock is denied.

Gather loose resources first, craft tools, and establish a camp with storage. Craft a frostweave cloak or carry an equipped torch before exploring Whitewind. Explore the world atlas and journal to find landmarks and guardian offerings.

### Saves

The original local-storage key and save version are retained. Existing worlds gain the outer wilderness once, preserving their seed, original resource IDs, player inventory, buildings, graves and guardian progression. New games include the expansion from the start. Export a JSON backup before upgrading or changing devices. Saves are local to the browser origin, not cloud-synchronised.

### Testing and limitations

JavaScript syntax, world expansion/idempotence, original resource preservation, unique resource IDs, initial boot, menu rendering, discovery and one-time caches, well construction and water collection, new guardian summoning, render-function execution and save validation passed isolated JavaScript tests with mocked DOM, WebGL and storage. Actual GPU rendering, pointer lock, real browser persistence and end-to-end balancing still need live playtesting. No multiplayer or cloud sync.
