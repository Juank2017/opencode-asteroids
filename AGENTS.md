# AGENTS.md

HTML5 Canvas Asteroids clone. No build step, bundler, dependencies, or tests.

## Run

Open `index.html` directly, or serve the folder:

```bash
npx serve .
```

There is no test suite, lint, or typecheck. Verify changes by playing the game.

## Structure

- `index.html` — page shell and inline CSS only; loads `game.js` via a plain `<script>` (no modules).
- `game.js` — the entire game: classes (`Bullet`, `Asteroid`, `PowerUp`, `Ship`, `Particle`), update/draw functions, and the `requestAnimationFrame` loop.
- `README.md` — controls, scoring, and features.

## Gotchas

- Canvas size is hardcoded twice: `width="800" height="600"` in `index.html` and `W`/`H` in `game.js`. Keep them in sync.
- Game state lives in module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `powerups`, `score`, `lives`, `level`, `state`) initialized by `initGame()` at the bottom of the file. There are no exports.
- State machine: `'playing' | 'dead' | 'gameover'`. `dead` is a 2s respawn pause; `gameover` waits for Space.
- Power-ups: only `PowerUp` ("velocidad"). Asteroids drop one with 15% chance (max 1 on field, 10s TTL); collecting gives a 5s ×2 displacement multiplier (`ship.speedBoost`), cleared by `Ship.reset()` on respawn or level change.
- Input: `keys` is held state; `pressed(code)` consumes `justPressed[code]` — call it once per frame per key, since it clears the flag.
- All movement is dt-based, with `dt` clamped to 0.05 in `loop()`. New entities must take `dt` in `update(dt)`; don't use per-frame constants.
- World is toroidal: positions must go through `wrap(v, W/H)`. Note that collision `dist()` is *not* wrap-aware, so objects across the screen edge never collide.
- `RADII`, `SPEEDS`, `POINTS` are indexed by asteroid size 1–3 (index 0 is unused); splitting always steps size down by one.
- UI/HUD strings and code comments are Spanish; keep that convention when editing.
