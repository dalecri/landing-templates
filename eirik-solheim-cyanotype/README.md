# Eirik Solheim — Cyanotype, Bergen

A calm one-page portfolio for a cyanotype printmaker: hold one button and a kelp-and-gable print turns from pale coated paper to Prussian blue, timed by Bergen's real sky.

## The persona (fictional)

**Eirik Solheim**, a cyanotype printmaker working in Sandviken, Bergen, printing ferns, kelp and boathouse timber drawings in daylight. Eirik and his work are invented for this template. (Shelved in October 2026 as "Soren Lindqvist"; renamed Eirik Solheim on Nov 5, 2026 to end the collision with the shelf's other Soren Lindqvist, the Reykjavík acoustic diffuser maker.)

## How the page works

- `index.html` is the whole template in one file (about 19 KB). Only external calls: Google Fonts (Newsreader, Space Mono) and one Open-Meteo fetch for Bergen's current UV and cloud cover.
- **The print:** one button, "Hold to expose". Holding it turns the hero print blue while the plant stays white, like a real cyanotype. A full print offers "Coat fresh paper". Only the print changes colour, not the page.
- **Live sky:** Bergen's UV index sets how long the hold takes and fills one quiet line ("Bergen now: overcast, UV 0.6..."). Offline, the line stays empty and a default speed is used.
- **Prints:** six cards, each with a title and size, that develop slowly as they scroll into view (instant under reduced motion).
- **Process and contact:** three one-line steps (Coat, Expose, Wash), then a big email link.
- Rebuilt on Dec 22, 2026 from the original 87 KB version (exposure bench, filters, calculator, dossier generator) to make it calmer.

## Reusing it

1. Knobs are at the top of the CSS (`--paper`, `--ink`, `--raw`) and the script (`CITY`, `LATITUDE`, `LONGITUDE`, `HOLD_SECONDS_DEFAULT`, colours).
2. Swap the persona: name, sentence, the six prints, the email.
3. Point the latitude and longitude at the new persona's city.
