# Cris Studio, the owner's portfolio as a voxel room

Real content, like cris-home and cristobal-dalessio: **Cristobal's own portfolio**, built around his studio drawn as a small isometric voxel room.

## What's on the page

- **The room:** every object is one of his apps. The MIDI keyboard is Loop Forge, the drum pad is HYPERGRID, the iPad is the vault, the yellow folder box is Pocketful, the navy and red books are WordNest and Kotonoha, the dollhouse is TwoStoryTails House, the pink plant is 2048 Bloom, and the orange phone on a tripod is Cue. The four cats live in it too (Cali in her bed, Neo beside her, Diego on the chair, Ramses on the cat tree).
- **Picking:** hover or tap an object and it lifts with an accent outline, and the card beside the room shows the app (kind, live or in-progress dot, blurb, link). Until someone touches the room it tours the apps on its own; a pager (1/9) steps through them too.
- **Time of day:** the window sky and desk lamp follow Quebec time, with a rough seasonal sunrise and sunset: day, orange dusk, and night with stars and the lamp glowing.
- **Below:** plain rows for work, the cats, experience and school, then the contact block.

## How it works

- `index.html` is the whole page in one file. The only outside call is Google Fonts (Geist, Geist Mono).
- The room is an SVG made from boxes (x, y, z, width, depth, height, colour) in `buildRoom()`, each part commented. Boxes are sorted back to front and drawn as three shaded faces; flat "decals" (window, keys, book labels, cat eyes) are painted on a face.
- Everything editable sits in the SETTINGS block at the top of the script: `ME`, `PROJECTS` (each with its room object), `CATS`, `ABOUT`, `XP`, `EDU`, `TOUR_SECONDS`. Page colours are the `:root` variables.

## Reusing it

1. Swap the SETTINGS content for the new person's.
2. To give an app a different object, change its `obj`, or add `o: 'yourId'` to the boxes you want clickable in `buildRoom()`.
3. Change `timezone` in `ME` to move the room's clock.
