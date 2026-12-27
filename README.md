# CEYLON ODYSSEY — The Island Experience
Prototype 0.2.1 — startup compatibility patch

## Run
Requires internet access to load Babylon.js from a free CDN.
1. Extract the ZIP.
2. Run `python3 -m http.server 8000` in this folder.
3. Visit `http://localhost:8000`.

## iPhone instructions
Open the game in Safari, not the Facebook in-app browser:
- In Facebook's browser, tap `…` and choose **Open in Safari**.
- If the 3D engine still does not load, check the connection and reload.

## Controls
WASD / arrow keys: move · E: interact / enter or exit tuk-tuk · C: switch camera · drag: look around.
Mobile: joystick and on-screen buttons.

## Compatibility update
This version tries three free Babylon.js CDN endpoints in sequence. It checks WebGL support and displays a readable error screen instead of remaining on the loading screen indefinitely.

## Prototype limitations
The scene uses procedural 3D geometry as a first playable vertical slice. Detailed photorealistic GLB assets, full Sri Lankan terrain/road coverage, vehicle physics, NPCs, wildlife AI, and persistence are later milestones.
