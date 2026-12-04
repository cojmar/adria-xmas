# adria-xmas

Collection of standalone single-file browser mini-games (Christmas/arcade themes).
Each game is ONE self-contained `.html` file: inline `<style>`, inline `<script>`, canvas rendering.
No package.json, no build system, no test suite, no git repository — `git` commands fail here.

## Files

- `Drifting_Santa.html` · `F1_Racer.html` · `Hakuna_Matata.html` · `Kage_Wanderer_blade.html`
- `Neon_Swarm.html` · `Piano_Isle.html` · `SnakeZ.html`
- Naming convention: `Game_Name.html` (underscores, capitalized words). A new game = one new file, all code inline.
- One external dependency: `F1_Racer.html` loads three.js r128 from cdnjs (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`). It needs network access; all other games are fully offline.
- `Drifting_Santa.html` embeds `data:` URIs (base64 assets) — do not reformat those lines.

## Dev / test

There are no build, lint, or test commands. Verify a change by opening the file in a browser (file:// works) and checking the console for errors:

    # open in a browser, e.g.
    xdg-open F1_Racer.html

The browser-CDP workflow (`new_tab` + console/page inspection) works for testing games; games react to keyboard (WASD/arrows/SPACE) and touch input.

## Code conventions (observed in all files)

- Dense, minified-style code: multiple statements per line, no whitespace in CSS, NO comments. Match this style when editing.
- Short variable/function names (`cv`, `ctx`, `S`, `tone()`, `hud()`), single-letter DOM ids (`#c`, `#cv`, `#hud`, `#pb`).
- One `requestAnimationFrame` loop per game; `dt` is clamped (`Math.min(0.04..0.05, ...)`) to avoid physics blowups after tab-switch.
- Canvas HiDPI: `resize()` sets `DPR = Math.min(devicePixelRatio, 2)`, `cv.width = W*DPR`, `ctx.setTransform(DPR,0,0,DPR,0,0)`.
- Audio is synthesized with WebAudio (oscillator `tone()`, noise buffer); `AudioContext` is created lazily and resumed on user gesture — never instantiate it at page load.
- Mobile-first: viewport meta with `maximum-scale=1,user-scalable=no`, touch zones/pad buttons alongside keyboard handlers, `@media` breakpoint tweaks.
- Per-game state lives in one object (typically `S`); UI overlays are pre-built hidden `<div>`s toggled by class (`hidden`, `.ov`).

## Pitfalls

- Best-score localStorage keys are inconsistent, even within one file: `neonbest`, `driftingsanta` (win screen) and `santarush` (game-over) in Drifting_Santa, `snake2_jokes_v2` in SnakeZ. Grep the exact key before changing score logic; localStorage access is wrapped in try/catch.
- Files are large (up to ~1900 lines) and dense: read with offset/limit windows, don't dump whole files; syntax-check JS only by loading the page in a browser (no standalone linter configured).
- `SnakeZ.html` uses `performance.now()` + setInterval game step, not the rAF loop, for its snake step timing.
- No version control: edit a file in place, keep one copy; there is no way to revert.
