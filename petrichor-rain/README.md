# Petrichor Rain — portfolio template

A personal portfolio built on the **Rain on Glass** engine from the ASCII-VISUAL-PROJECTS collection. The page is a rainy window drawn in text characters: fog mists the glass, drops gather and run, and dragging wipes it clear. The person's name is written into the fog as if with a finger, slowly mists over, and gets written again. Scroll, and a sheet of paper slides up over the glass with the portfolio on it.

Redone in December 2026. It replaced the earlier Petrichor product page (Maren Ilves, rain recordings), keeping only the rain.

## The persona (fictional)

**Wren Okada**, an interaction designer in Vancouver. Projects, studios and the email address are invented; swap in a real person and the structure holds.

## What's inside

- `index.html` — the whole template in one file: the rain engine (fog grid, running drops, finger wipe, name-in-the-fog mask), a paper label on the first screen, and a paper sheet with intro, an expandable project index (with small ASCII pictures), about, experience and contact.
- External: Google Fonts only (Archivo Black for the name in the fog, Hanken Grotesk for text, Space Mono for the rain). Fallbacks keep the look if they fail.

## Reusing it

1. **Name in the fog:** change `NAME_IN_FOG` at the top of the script (`\n` starts a new line).
2. **Projects:** edit the `WORK` list in the script; each entry has a name, year, kind, text, role and a small ASCII picture.
3. **Colours and fonts:** the `:root` block at the top of the CSS (`--paper`, `--ink`, `--accent`).
4. **Outside the window:** `SCENE` picks `city`, `forest` or `harbour`; `RAIN` sets how hard it rains.
5. **Copy:** the label, intro, about and experience are plain HTML.

## Notes

- `prefers-reduced-motion` is honoured: one still, half-fogged frame with the name written in.
- Touch: swiping sideways wipes the glass; swiping up and down scrolls the page.
- The canvas sits fixed behind everything; the first screen lets pointer events through to it.
