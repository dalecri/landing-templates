# Cris Canoe, the owner's portfolio as a low-poly lake

Real content, like cris-studio and cris-home: **Cristobal's own portfolio** as a late-90s style 3D game scene. You paddle a red canoe around a lake, and each landmark on the shore is one piece of his work.

## What's on the page

- **The stops:** log cabin (intro), TÉLÉPHONE booth (Media Hotline), covered bridge (StatCan social), two-storey cat house (TwoStoryTails), cutaway room (Lofi Rooms), book lighthouse (Lamplight), stone chess pieces (Iso Chess), nest (WordNest), glass dome (Pomodoro Terrarium), campfire (contact).
- **Getting around:** scroll, drag, arrow keys, the round arrows, or the lake map. Each stop has its own link, such as `#lamplight`.
- **Look:** one small see-through card in the lake's own colours, which melts away while you paddle.
- **Winter / Autumn:** repaints the whole scene as a snowy night, or back to autumn dusk.
- **Sound:** water and soft plucked notes, off until pressed.
- **List:** everything as plain text. It also opens by itself if the browser can't run 3D.
- With reduced motion on, the canoe jumps between stops instead of paddling.

## How it works

- `index.html` is the whole page in one file. It needs internet for Three.js (jsDelivr, pinned 0.147.0) and Google Fonts (Figtree).
- No image or model files: every texture is a tiny painting made in code, and every model is built from simple shapes. Light is baked into the corners once per season.
- The reflections are a flipped copy of the scene under see-through water.

## Reusing it

1. `KNOBS` at the top of the script: pixel size, paddle speed, tree count, starting season, canoe, jacket and hat colours. Lower `trees` first if a device is slow.
2. `STOPS`: the text, numbers and links for each stop, in paddling order. `build` picks which landmark stands there.
3. `SEASONS`: sky, fog, light and water colours. The card and button colours are the two `:root` lines near the top of the file, one per season.
4. New landmarks go in `BUILD`. Each is drawn facing the water, with y = 0 at the ground.
