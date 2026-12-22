# Mara Vale — Ceramics, Montréal

A ceramicist's portfolio built around a working potter's wheel: a lit, speckled pot spins in front of a giant raised name. Drag the clay to reshape it; let go and it is fired in a kiln flash and comes out glazed.

## The persona (fictional)

**Mara Vale**, a ceramicist in Montréal throwing small batches of tableware in a shared studio: simple curves, earthy glazes, and the small irregularities that let a handmade piece feel at home. Five forms, each with its own glaze: Gathering bowl (celadon), Window vase (ash), Evening plate (shino), First cup (tenmoku, with a handle), Still bottle (copper red). Contact is a placeholder address (hello@maravale.example). Mara and her work are invented for this template.

## How the page works

- `index.html` is the whole template in one file (36464 bytes). Only external call: Google Fonts (Archivo). No weather, no network data.
- **The wheel:** the pot is drawn pixel by pixel on a canvas as a shape spun around its middle, with real light, gloss, iron specks, throwing rings, an unglazed foot and drips at the glaze line. A depth buffer keeps rims, insides, floors and shoulders overlapping correctly.
- **Throwing:** drag sideways to push the wall in or out at that height, drag up to pull the pot taller. Letting go fires it: a short orange kiln flash, then the glaze. Tapping a form's name raises that shape from the clay and fires it.
- **The name:** a giant raised "Mara Vale" in Archivo, its 3D side built from stacked text shadows, sits behind the pot so the pot overlaps it.
- Draws less detail by itself if a device is slow; pauses when the wheel is off screen; respects reduced motion.

## Reusing it

1. Swap the persona: name, city, studio line, and the five forms with their one-liners.
2. Forms and glazes are plain data at the top of the script (`FORMS`, `GLAZES`), with the main knobs (spin speeds, firing time, camera tilt, detail) above them.
