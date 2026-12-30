# Parking-Jam-Escape

A tap-to-exit parking puzzle with 300 levels. Tap a car that has a clear road to the edge of the board to send it out. A wrong tap crashes the car and costs your only life.

## Features

- **300 levels** that get harder in steps of 20: the board shrinks from 9x9 to a 5x5 floor, cars get shorter, and more cars block each other.
- **Full boards:** every cell is always filled with a car, so no empty gaps.
- **Always solvable:** each level is checked with a solver before it is shown.
- **Cars, vans and buses** with exit arrows and headlights.
- **One hint per level** (highlights a car that can leave).
- **Revive** after a failure (video ad stub, see below) or retry.
- **Star rating:** 3 stars with no hint or revive, 2 with one, 1 with both.
- **Controls:** tap to exit a car, two-finger pinch to zoom, drag to pan when zoomed.
- **Sound effects** and spoken "Oops!" and "Level complete!" messages.
- **Progress** is saved in the browser's localStorage.

## Run locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repository and push this folder to it.
2. Go to **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/pages.yml` publishes the game.

## Project structure

```
index.html                  the whole game (HTML, CSS and JavaScript in one file)
.github/workflows/pages.yml GitHub Pages deploy workflow
.nojekyll                   stops GitHub Pages from running Jekyll
LICENSE                     MIT license
```

## Level generator

The logic is in the section marked `LOGIC START` / `LOGIC END` in `index.html`:

- `params(n)` sets the board size, weights for car lengths, and the minimum number of blocked cars for level `n`.
- `tile()` covers the whole board with cars of length 2 to 4.
- `buildCars()` gives each car an exit side and works out its path to the edge.
- `isSolvable()` checks that every car can be removed in some order.
- `genLevel(n)` retries with new seeds until a level passes all checks.

## Ads

The rewarded video ad is only a stub. The "Ad complete (test)" button stands in for a real ad. To add a real ad network, replace `openAd()` with the network's rewarded-ad call and call the callback only when the viewer has watched the ad.

## License

MIT. See `LICENSE`.
