# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Classic Tetris in vanilla JavaScript + Canvas 2D. No dependencies, `package.json`, build step, linter, or tests; keep it that way unless asked. Verify changes by playing in a browser.

## Running

Open `index.html` directly (`start index.html` on Windows), or serve the folder statically:

```bash
python -m http.server 8000   # or: npx serve .
```

## Architecture

All logic lives in `game.js`, a classic (non-module) script loaded at the end of `<body>`. It looks up DOM elements by ID at load time and calls `init()` immediately. Game state is a set of module-level `let` variables, all reset in `init()`; new state must be reset there too, since the restart button just calls `init()`.

- **Cell values are color indices.** `0` is empty; `1`–`8` identify the piece type. The same number is the index into `PIECES`, the non-zero value inside each shape matrix, and the index into `COLORS`. Adding a piece means updating both arrays consistently; `randomPiece()` derives the count from `PIECES.length`.
- **Movement goes through `collide(shape, x, y)`**: test the candidate position first, then mutate `current`. Rotation (`tryRotate`) tries horizontal kicks of 0, ±1, ±2; this is not SRS.
- **Piece lifecycle**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. It is reached from three places: gravity in `loop()`, `softDrop()`, and `hardDrop()`. `spawn()` calls `endGame()` if the new piece collides, so game over can be triggered either inside a `loop()` frame or from a `keydown` handler.
- **Loop control**: `loop()` always reschedules itself through `requestAnimationFrame` and doesn't check `paused` or `gameOver`. Pausing and game over rely on `cancelAnimationFrame(animId)`, which has no effect on the frame currently executing.
- **Rendering**: `draw()` repaints the whole board every frame. The next-piece preview (`drawNext()`) and the score panel (`updateHUD()`) are updated only when explicitly called.
- **Overlay**: a single `#overlay` element serves both PAUSA and GAME OVER, toggled with the `hidden` class.

## Coupled values

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating `width`/`height` of `<canvas id="board">` in `index.html` (`COLS × BLOCK` by `ROWS × BLOCK`).
- The initial drop interval (`1000`) appears in both `init()` and the speed formula in `clearLines()`.
- Controls are documented in both the `index.html` side panel and `README.md`.

## Language

The README and player-facing messages are in Spanish; the panel labels (SCORE, LINES, LEVEL, NEXT, CONTROLS), GAME OVER, and code identifiers and comments are in English.
