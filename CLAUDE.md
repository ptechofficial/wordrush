# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**WordRush** — a typing-practice arcade game with a flat, modern "sunset arcade" look (warm
purple/magenta/orange gradient palette) and a reactive cartoon mascot. There is no build step, no package
manager, and no framework. The site is **two self-contained HTML files**, each with its own inline CSS/JS and
its own font pairing (Google Fonts via `<link>`):

- **[index.html](index.html)** — the marketing **landing page** (the site front door, served at `/`). A
  distinct "dusk arcade" aesthetic: near-black plum canvas with ember-glow gradient mesh, **Unbounded**
  (display) + **Space Mono** (body) fonts, an ambient falling-letter `<canvas>`, keycap-style CTAs, scroll
  reveals (IntersectionObserver), a looping typed-word demo, and the game's mascot SVG reused for brand
  continuity. Respects `prefers-reduced-motion`. All CTAs link to `game.html`.
- **[game.html](game.html)** — the actual **game** (formerly `index.html`). Flat "sunset arcade" look,
  **Baloo 2** (headings/buttons) + **Poppins** (HUD/body/canvas text). Its start screen has a `⌂ HOME` link
  back to `index.html`. All game logic is vanilla JS in one `<script>` block.

The two pages are intentionally styled differently (landing = bold editorial hero; game = playful flat UI)
but share the sunset color family and the mascot for brand cohesion. When editing, keep each file
self-contained — do not extract shared CSS/JS across the two.

## Running / previewing

Open `index.html` (landing) or `game.html` (game) directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 4173
```

The static server serves `index.html` (the landing) at `/`, and the game at `/game.html`. A launch config is
already defined in `.claude/launch.json` (server name `wordrush`, port 4173) — use the Preview tooling's
`preview_start` with name `wordrush` rather than inventing a new server config. Note: the headless screenshot
tool mis-captures this page at large scroll offsets (blank upper region) due to fixed backgrounds — the DOM
state is authoritative; to screenshot lower sections, use a tall viewport + `document.documentElement.style.zoom`
to fit the page at scroll 0 rather than scrolling.

There are no automated tests, lint config, or build/CI commands in this repo. Verification is done manually
in a browser (see "Verification approach" below).

## Game architecture (all inside `game.html`)

The file is organized top-to-bottom as: `<style>` → DOM (`<canvas>` + HUD + two overlay screens) →
`<script>`. Within the script, in order:

- **`SoundFX`** — a self-contained module wrapping the Web Audio API. All sound effects are synthesized at
  runtime with oscillators (square/triangle/sawtooth waves) — there are no audio files. `SoundFX.resume()`
  must be called on first user interaction to satisfy browser autoplay policy (already wired into the
  `keydown` listener and all button click handlers).
- **`Mascot`** — a small IIFE controller (same pattern as `SoundFX`) that drives the reactive mascot character
  (`#mascot`, an inline SVG in the DOM). It toggles a CSS class on `#mascot` (`idle`/`happy`/`oops`/`sad`/
  `cheer`/`defeated`) — CSS handles the actual animation/face-swap per class; `Mascot` just manages which
  class is active and auto-reverts transient reactions back to `idle` after a timeout (`defeated` is the one
  state that holds until `Mascot.idle()` is called explicitly, e.g. from `startGame()`/`goToMenu()`). Hooked
  into the existing gameplay functions (`completeWord()`, `handleChar()`'s error branch, `loseLife()`,
  `endGame()`) as one-line additions — it does not change any gameplay logic itself.
- **`WORDS` / `DIFFICULTY`** — hard-coded word lists tiered by length (`short`/`mid`/`long`) and difficulty
  presets (`easy`/`medium`/`hard`) controlling which pools are used, fall speed, spawn rate, and starting
  lives.
- **Module-scoped `let` game state** (`state`, `words`, `particles`, `typed`, `activeWord`, `score`, `combo`,
  `level`, `lives`, etc.) — this is *not* attached to `window`; it lives in the script's lexical scope. When
  driving the game programmatically (e.g. via `preview_eval`), reference these variables directly rather than
  via `window.foo`.
- **Word/particle lifecycle** — `spawnWord()` creates falling words; `update(dt)` moves them and checks for
  floor collisions; `completeWord()` / `loseLife()` handle clearing vs. missing a word (particle burst, sound,
  combo/score/level bookkeeping).
- **Input handling** — a single `keydown` listener on `document` drives everything: letter keys feed
  `handleChar()`, which finds the best-matching on-screen word by prefix (`findActiveWord()`), locks onto it,
  and completes/errors it. Backspace, Escape, Enter, and `M` (mute) are handled contextually based on `state`.
- **Screen state machine** — `state` is one of `'start' | 'playing' | 'gameover'`, matching the three DOM
  overlay sections (`#startScreen`, `#gameoverScreen`, and the always-visible `#hud`/canvas). Transitions:
  `startGame(diffKey)`, `endGame()`, `goToMenu()`. `goToMenu()` returns from Game Over back to the start
  screen (wired to both the "MAIN MENU" button and the Escape key while `state === 'gameover'`).
- **Render loop** — a single `requestAnimationFrame` loop (`loop(t)` → `update(dt)` → `render()`) draws
  everything each frame directly to the 2D canvas context: starfield, falling words (with per-character
  coloring for the typed prefix vs. remaining letters, plus a "danger" color shift near the floor), particle
  bursts, screen-shake offset, and the error flash overlay.
- **Persistence** — high score only, via `localStorage` key `wordrush_high`.

## Conventions specific to this repo

- Keep each page (`index.html`, `game.html`) self-contained with its own inline CSS/JS — this is a deliberate
  zero-build, zero-dependency design, not an oversight. Don't split into separate `.js`/`.css` files, share
  code across the two pages, or introduce a bundler/framework unless explicitly asked.
- Sound effects are synthesized, not sample-based. Add new effects by composing `tone()`/`seq()` calls in
  `SoundFX` rather than adding audio assets.
- Word lists and difficulty tuning are plain data (`WORDS`, `DIFFICULTY`) — extend those objects rather than
  branching game logic on difficulty name.

## Verification approach

Since there's no test suite, changes are verified by actually running the game in a browser: start the
`wordrush` preview server, load the page, and drive interaction either via UI clicks/keyboard or by calling
the module-scoped functions directly through `preview_eval` (e.g. `spawnWord()`, `startGame('easy')`,
`endGame()`) to exercise state transitions without waiting on real-time gameplay. Check
`preview_console_logs` for errors after any change.
