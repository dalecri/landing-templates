# Apple Finder, About Me

An about-me page you browse like a Mac Finder window (computer and iPad) or the iPhone Files app (phone): folders, icon and list views, search, and previews for a note, a résumé, pictures and web projects.

Persona: Noa Castell, a fictional product designer in Halifax. All links point to example.com.

Origin: built April 2026 as dalecri/apple-finder-aboutme; shelved 2026-10-28 during the repo consolidation. Rebuilt 2026-12-22 in plain JavaScript (was React + Babel + Tailwind from CDNs), with broken controls fixed and the personal content replaced by a made-up person.

## Files

- `index.html` — everything (43,421 B).

## Dependencies

None. One HTML file with no outside scripts, fonts or images (the pictures are drawn as inline SVG), so it works offline.

## Reuse hooks

- **Look:** the "MAIN KNOBS" block at the top of the `<style>` (accent colour, window size, sidebar width, icon size).
- **Content:** the "MAIN KNOBS" block at the top of the `<script>`: `PROFILE` (name, role, email), `FILES` (every folder and file), `SIDEBAR` and `TABS`.
