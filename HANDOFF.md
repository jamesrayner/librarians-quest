# Librarian's Quest: handoff notes

## What this is

Librarian's Quest is a small browser arcade game prototype. The idea comes from a joke prop in *Nathan for You* (S1E3, "Clothing Store / Restaurant"). In that episode Nathan hides inside a fake arcade cabinet called "The Librarian's Quest". The prop was built so nobody would ever play it: it costs $20 per play, takes quarters only, and its only moves are **Read**, **Index** and **Shhhh**. This project imagines what the game would be like if it really existed.

Only the concept is borrowed. The game, art and code are all original, and nothing from the show (characters, footage, logos) is used.

- Repo: `jamesrayner/librarians-quest`. Everything is on `main`; the first commit is `637d2e6`, "First cut draft of the app".
- Files: `index.html` (a static landing page with instructions and a link into the game), `librariansquest.html` (the whole game — this was the original `index.html`), and `README.md`.
- To run it, open `librariansquest.html` directly in a browser (or `index.html` and click through). There's no build step, server or dependencies. The only external request is Google Fonts (Press Start 2P and Courier Prime), with monospace fallbacks if they don't load.
- A playable copy was also published as a private claude.ai artifact: https://claude.ai/artifact/Ds4z11PmihVyFgjc7ccsvA

## Status

- First playable prototype. It was tested headlessly with Playwright: a full game from inserting coins to game over runs with no console errors, and there's no horizontal scroll down to 360px wide.
- **The difficulty has not been tuned by real play.** That's the most likely next job.
- The previous cloud session couldn't push to this repo (GitHub returned 403 because the Claude GitHub App wasn't installed on it), so the user pushed `main` themselves. Check whether you can push before relying on it.

## How the game plays

You're a librarian in a top-down reading room. A **noise meter** rises, and if it reaches 100% the game is over ("TOO LOUD! The library has fallen into chaos").

- **READ** (`Z`/`J`, hold): stand next to a patron showing **?** to answer their question before their patience bar runs out. If it runs out, they turn loud ("HELLO??").
- **INDEX** (`X`/`K`): pick up a stray book from the floor (you can carry up to 5), then press it at the shelf whose call number and color match. The shelves are 500 Science (teal), 700 Arts (violet), 800 Literature (red) and 900 History (amber). Pressing at the wrong shelf shows "WRONG SECTION". Each book you carry slows you down.
- **SHHH** (`C`/`L`/`Space`): sends out a ring that silences every loud patron within the radius. It has a 1-second cooldown, shown as the "SH" bar in the HUD.
- **Move:** arrows or WASD, or the on-screen joystick (pointer events, works with touch).
- **Coin door gag:** $20.00 per play, quarters only. The buttons are "Insert quarter" (+$0.25) and "Insert roll ($10)" (+40 quarters). `5` inserts a quarter and `1`/`Enter` starts (these are MAME's default keys). Starting deducts $20.00.
- **Levels:** every 60 seconds the level goes up, with a +100 bonus and a banner. The levels are named OPENING TIME, AFTER SCHOOL, STORY HOUR, EXAM WEEK, SUMMER READING, LATE FINES and CLOSING TIME.
- The high score is saved in `localStorage` under the key `lq-hi`, with every access wrapped in try/catch.

## Code map (`librariansquest.html`)

It's one file: CSS in `<style>`, the page markup, then one IIFE in `<script>`.

**Page:** the arcade cabinet, made of a marquee, a CRT bezel holding `<canvas id="screen" width="320" height="240">` (scaled up with `image-rendering: pixelated` and a scanline overlay), a control panel (`#stick` joystick and three `[data-act]` buttons) and a coin door (`#credit` LED, `#coin`, `#roll`, `#start`, `#mute`). Below the cabinet, a library catalog card (call number 794.8 LIB) explains how to play. The look is single-theme dark on purpose: mahogany, brass and banker's-lamp green, with color tokens on `:root`.

**Script sections, in order:**
1. **Constants:** `W/H = 320x240`, `T = 16` (tile size), a 20×15 grid, `SECTIONS`, `SHELVES`, `TABLES`, `LEVELS`, `LOUD` (patron noise types: RING!, BLAH, CRUNCH, LA LA, LOL) and palettes.
2. **Map:** `grid[r][c]` codes: 0 floor, 1 wall, 2 shelf (rows 1–2), 3 table (rows 6 and 10, columns 3/9/15, each 2 tiles wide), 4 chair, 5 desk (row 13, columns 1–4), 6 return cart (row 13, columns 17–18). `SEATS` (24 of them) is derived from the tables; each seat has a `face` (1 = facing the camera) and an `aisle` row. Collision is an AABB check against solid tiles (`blocked()`).
3. **Static background:** `buildBG()` draws the map into an offscreen canvas. It runs again once the fonts load, because the shelf plates use canvas text.
4. **State:** `state` is `attract`, `play` or `gameover`. There's also `cents`, `score`, `level`, `noise`, the `patrons`/`books`/`rings`/`floats`/`carry` lists, and `player`.
5. **Patron state machine:** `arrive → calm → (loud | question | leave)`. Shushing moves `loud → shushed → calm`, and answering moves `question → answered → calm`.
6. **Actions:** `doShhh()`, `doIndex()`, `readEdge()`. READ progress is handled inside `update()` while it's held.
7. **`update(dt)`**, **drawing** (`drawPatron`, `drawPlayer`, `drawBubbles`, `drawHUD`, `drawAttract`, `drawGameOver`), and the **rAF loop** (dt capped at 0.05).
8. **Audio:** WebAudio square/triangle tones and a band-passed noise "shhh" (`SFX.*`). The context unlocks on the first user gesture.
9. **Input:** button presses go into `pressQueue` and held buttons are tracked in `held{}`. Keyboard maps are `KEYMOVE` and `KEYACT`.

## Tuning knobs (current values)

Retuned 2026-11-29 for a cosier, slower pace — see "Tuning history" below for the previous arcade-tense values.

| Thing | Value |
|---|---|
| Player speed | `68 - 4 × booksCarried` px/s |
| SHHH radius / cooldown | 50 px / 1.0 s |
| READ range / time to answer | 28 px / 1.1 s held |
| Pickup range / carry limit | 14 px / 5 |
| What a calm patron does next | 22% loud, 40% question, 38% leave (75% of leavers drop a book) |
| Calm duration | `rand(3–8) s / (1 + 0.08 × (level − 1))` |
| Loud patron noise | `4 + 0.5 × level` per second each |
| Floor book noise | 0.25 per second each (at most 14 books) |
| Noise decay | 3.5 per second |
| Question patience | `max(9, 14 − 0.5 × level)` s |
| Patron spawn interval | `max(3.2, 9 − 0.5 × level) × rand(0.8–1.3)` s; cap `min(24, 3 + level)` |
| Returned books (at the cart) | every `rand(10–16) / (1 + 0.08 × level)` s |
| Level length | 60 s |
| Scoring | shush `10 × n²` (n patrons at once); answer `25 + 2 × ceil(patience left)`; shelve `15m + 5m(m−1)` for m books at once; level-up +100 |

If nobody plays, the noise meter still fills over time (book-floor noise keeps accruing while decay has nothing else to offset), just more slowly than before.

### Tuning history

The original (untested-by-play) arcade-tense values, for comparison: player speed `74 - 5×carried`; calm-duration divisor `1 + 0.18×(level−1)`; loud-patron noise `6 + 0.9×level`; floor-book noise `0.45/s`; noise decay `2.5/s`; calm odds 38/34/28 (loud/question/leave); question patience `max(6, 11.5 − 0.6×level)`; spawn interval `max(1.8, 6.5 − 0.6×level)`, cap `4 + 2×level`; book returns `rand(8–14) / (1 + 0.12×level)`; level length 40s.

## Things to keep in mind

- Keep it a single self-contained `index.html` unless the user asks otherwise. The only external resource is the Google Fonts stylesheet.
- It has to work on phones: touch controls use pointer events with `setPointerCapture` and `touch-action: none`, and nothing may cause horizontal scroll at 360px.
- To republish the claude.ai artifact, remove the `<!doctype html>`, `<html>`, `<head>`, `<meta charset>`, `<meta viewport>`, `</head>`, `<body>`, `</body>` and `</html>` lines first, because the artifact host adds its own page skeleton. Keep `<title>` near the top.
- `prefers-reduced-motion` turns off the screen shake, the bobbing and jiggling, and the START button pulse.

## Possible next steps

- Play it and tune the difficulty (see the table above).
- Animate patrons walking in and out through the door instead of fading.
- Add a READ animation or page-flip sound, and more variety in patron noises and questions.
- Add a pause key and an operator "free play" toggle.
- Add a high-score table with initials, as on a real arcade cabinet.
