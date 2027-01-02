# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Tetris in vanilla JavaScript, HTML5 Canvas and CSS. No dependencies, `package.json`, bundler or transpiler. The README and all user-facing strings (and `lang="es"`) are in Spanish; identifiers and code comments are in English. HUD labels (`SCORE`, `LINES`, `LEVEL`, `NEXT`) are in English.

## Running

There is no build, lint or test setup. Verify changes by playing in a browser:

```bash
start index.html               # open directly (Windows)
python -m http.server 8000     # or serve, then open http://localhost:8000
```

## Architecture

`index.html` holds the DOM, `style.css` the dark theme, and `game.js` all the logic. `game.js` is a classic script (not a module) that looks up DOM nodes by id at load time and calls `init()` at the bottom.

- **State** is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `paused`, `gameOver`, `animId`, ...). `init()` resets all of them and is also the restart button handler, so any new state must be reset there.
- **Color index is the piece identity.** `COLORS` and `PIECES` are parallel arrays indexed 1–8 (index 0 is `null`). The non-zero values inside each piece matrix are that same index, and `merge()` copies them into `board`, where `0` means empty. Adding a piece means updating both arrays; `randomPiece()` derives its range from `PIECES.length`.
- **Piece lifecycle:** `lockPiece()` runs `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next` to `current` and calls `endGame()` if the new piece already collides. All movement and rotation is validated through `collide(shape, x, y)`.
- **Two paths drive the game:** the `requestAnimationFrame` `loop()` (gravity, using `dropAccum` against `dropInterval`, then `draw()`) and the `keydown` handler. Both can reach `lockPiece()`, so both can end the game. Pause and game over work by cancelling `animId`.
- **One overlay element** (`#overlay`) serves both pause and game over, with its title and score text set from JS.
- **HUD** is not reactive: call `updateHUD()` after changing `score`, `lines` or `level`.

## Sizing constraints

- Changing `COLS`, `ROWS` or `BLOCK` also requires updating `width`/`height` of `<canvas id="board">` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`).
- The preview canvas is 120×120 and `drawNext()` hardcodes a 4×4 grid of 30px cells, independent of `BLOCK`.
