# Priya Nair Weather Pond — personal portfolio over a live night pond

A **personal** portfolio page (nothing to buy) for a fictional freshwater ecologist, built on the **Weather Pond** engine from the ASCII-VISUAL-PROJECTS collection. The ASCII koi pond fixed behind the page shows the persona's town's **real current weather**, fetched live from Open-Meteo: rain stipples the surface, snow slows the koi, storms bring the rare lightning flash. Tap the water and the nearest koi swim over to look.

Redesigned in December 2026 as a night pond: near-black green water, one bright duckweed green, giant condensed capitals. The page is a stack of dark full-width bands with gaps of open water between them, like holes cut in ice, so the pond shows (and takes taps) all the way down.

## The persona (fictional)

**Priya Nair**, freshwater ecologist in Guelph, Ontario, studying the city's stormwater ponds. First screen: her name huge, Guelph's live temperature as giant outlined numbers, and a plain-text sky picker. Then Surveys (After the Rain; The Frog Call Index; The Inlet Atlas), Field notes (tap to open), About with a short path of years, and an all-green Write band with a fictional email address.

## What's inside

- `index.html` — the whole page in one file: the pond engine (character-grid water, ASCII koi, tap ripples, precipitation, weather-code behaviours) plus all sections as plain HTML.
- External: Google Fonts (Anybody, IBM Plex Mono) and the Open-Meteo API (no key). Offline, the pond stays calm and the readout says the sky is unreachable.

## Key settings

- **Colours and fonts:** the `:root` block at the top of the CSS (`--duckweed` is the one bright colour, `--hole` the height of each open-water gap).
- **Town, fish, speed:** the KNOBS block at the top of the script (`PLACE`, `REFRESH_MINUTES`, `KOI_COUNT`, `FISH_SPEED`, cell size, pond colours).
- **Sky picker:** Live (the fetched weather), Clear, Rain, Snow, Storm, and Pause. A manual pick overrides the fetch until Live is chosen again.
- `prefers-reduced-motion` draws one still frame with no lightning; the loop pauses when the tab is hidden.
