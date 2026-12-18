# Asteroids: Neon Drift

A fast, neon-styled Asteroids game that runs in a web browser. The whole game is one self-contained file, `index.html`, with no build step and no dependencies.

## Play

Open `index.html` in a modern browser. To serve the folder locally, run `python3 -m http.server 8000` and open `http://localhost:8000`.

Fly with inertia, split asteroids, chain kills for a score multiplier of up to ×8, collect shield shards, and watch for hostile saucers. Lasers, explosions, engine rumble, and the synthwave soundtrack are generated at runtime with the Web Audio API.

## Controls

| Action | Keyboard |
| --- | --- |
| Thrust | `W` or `Up` |
| Rotate | `A` / `D` or `Left` / `Right` |
| Fire | `Space` (hold to repeat) |
| Hyperspace | `Shift` or `X` |
| Pause | `P` or `Esc` |
| Mute | `M` |

Touch devices show on-screen rotate, thrust, FIRE, and WARP buttons during play. High scores are saved in browser storage.

## Deployment

Pushes to `main` deploy the game to GitHub Pages through `.github/workflows/pages.yml`. If the workflow cannot enable Pages automatically, set the Pages source to GitHub Actions in the repository settings.
