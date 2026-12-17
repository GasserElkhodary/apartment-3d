# Apartment 4A: 3D model

An interactive 3D model of the apartment, built with [three.js](https://threejs.org/) from the floor plan and walkthrough videos. It runs in the browser and has no build step.

**Live:** served by GitHub Pages from this repo (see the repo's *About* panel for the link).

## Using it
- **Overview / Top view:** drag to orbit, pinch or scroll to zoom.
- **Cutaway walls:** shows or hides the upper part of the walls.
- **Room buttons:** puts you inside a room at eye level. Drag to look around.

## Files
| File | Purpose |
|---|---|
| `index.html` | Viewer: rendering, materials, wall/opening builder, furniture builders, camera views, UI |
| `config.js` | **All layout data**: rooms, walls and openings, railings, furniture, camera views |

## Editing the layout (`config.js`)
All units are meters. `x` runs east and `z` runs south. `y` is up.

- `rooms`: `pts` is the floor polygon, `floor` is one of `tile|wood|bath|terrace`, and `view` sets the camera spot for the room button.
- `walls`: `[x1, z1, x2, z2, 'ext'|'int', openings]`. Each opening is `{at, w, type}`, where `at` is the distance from the wall start:
  - `door`, `main`: hinged door (`swing: ±1` sets the side it opens to)
  - `window`: needs `sill` and `h`; `frosted: true` gives frosted glass
  - `slider`: full-height glass door
  - `half`: half-height wall (`h`)
  - `gap`, `open`: no wall (`open` keeps a header above)
- `railings`: glass balustrade segments.
- `furniture`: `{t, x, z, r}`, where `t` is the builder type, `x`/`z` is the footprint centre and `r` is the rotation in degrees (0 = front faces south). Extra keys are passed to the builder, e.g. `w`, `kind`, `y0`, `h`.
  - Kitchen types: `base` (`kind: doors|drawers|sink|oven|dw|washer|blank`), `upper` (`y0`, `h` for full-height cabinets), `fridge` (`top`, `panels`), `hood`, `tall`.

To add a new furniture type, add a builder to the `F` object in `index.html`. Each builder returns a `THREE.Group` with its front facing `+z`.

## Running locally
The page uses ES modules, so it has to be served over HTTP:
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
