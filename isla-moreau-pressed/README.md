# Isla Moreau — Pressed Specimens, Asheville

A botanical illustrator's portfolio set on a dark moss table: hold the button and a walnut flower press comes down on a fresh sprig, then lifts to show it pressed flat on a herbarium sheet.

## The persona (fictional)

**Isla Moreau**, a botanical illustrator and small-batch herbalist in Asheville, North Carolina, drawing the plants of the Southern Appalachians from life and pressing the same specimens for the herbarium and the remedy shelf. Four sheets: Mountain Laurel (Craggy Gardens), Goldenrod (French Broad River), Black Cohosh (Pisgah Forest) and Rhododendron (Roan Mountain). Commissions by appointment; contact isla@moreau.studio. Isla and her work are invented for this template.

## How the page works

- `index.html` is the whole template in one file (22655 bytes). Only external calls: Google Fonts (Fraunces, Courier Prime) and the Open-Meteo fetch for live Asheville weather (35.5956, -82.5519), in Fahrenheit.
- **The press:** the first screen is a huge name, one "Hold to press" button and a fresh sprig standing off its sheet (drop shadow, curled leaves, closed flowers). Holding brings down a walnut board with brass wing nuts. At full hold it thuds, the plant flattens, the board lifts, the flower colour bleeds into the paper, tape strips appear and the typed label adds "Pressed <today>, <temperature> <sky>". The button then loads the next sprig.
- **The plants** are drawn in SVG by code with seeded randomness, so each one looks the same every visit: laurel, goldenrod, black cohosh, rhododendron.
- **Sheets:** the four pressed sheets with typed herbarium labels, slightly askew; each presses itself flat when scrolled into view.
- **Studio:** one sentence and a big email on a paper band.
- Knobs at the top: `HOLD_SECONDS`, `HERO_PLANT` ('random' or a plant name), `CITY`, and the colours in `:root`.

## Reusing it

1. Swap the persona: name, city, studio sentence, and the `PLANTS` labels.
2. Add a plant by writing a new drawing function in `DRAW` and an entry in `PLANTS` and `ORDER`.
3. Point `CITY` at the new persona's coordinates.
