# Vorlex Craft

A responsive 3D voxel sandbox built with Three.js.

## Play
Enable GitHub Pages for the `main` branch and root folder:
https://VANSHHGPRO120.github.io/voxel-driftt/

## Controls
- Desktop: WASD move, mouse look, Space jump, Shift sprint, left-click mine, right-click place, E inventory, 1–8 hotbar, Esc pause.
- Mobile: left joystick to move, drag the right side to look, and use the on-screen jump, mine, place and inventory controls.

## Current features
- Procedurally generated terrain, trees, grass, dirt, stone and sandy lowlands.
- Improved player-body collision and safer block placement to prevent blocks trapping the player.
- Smoother gravity, jumping, grounded checks and sprint movement.
- Refreshed glass-style interface and hotbar, plus antialiased rendering and directional shadows.
- Mine and place blocks, eight-slot hotbar, inventory and log-to-planks crafting.
- Day/night lighting, health and hunger meters.
- Automatic and manual local saves with save-format migration.
- Touch controls for mobile and keyboard/mouse controls for desktop.
- Local Three.js dependency; no external runtime CDN is required.

## Saves
World data is stored in browser local storage on the device used to play. It does not sync between devices. Clearing browser site data may erase the save.

## Third-party software
Three.js is included as `three.min.js` under its MIT license.
