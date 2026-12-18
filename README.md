# ModMode

Scan your car, try parts on it in 3D, get a quote. This repo is the public
web bay: a generated 4Runner prototype shell with swappable wheels/tires,
lift, light bar, and paint preview. Drag to orbit, pinch to zoom.

No hosted site — clone and run locally (below).

## Credits

- Wheel model: "Offroad Truck Wheel" by andersonfo, licensed
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), via
  [Sketchfab](https://sketchfab.com/3d-models/offroad-truck-wheel-6ebc61a1e30a4472ae456e8153d0fc82).
  Rescaled in the viewer to the selected tire size; texture size reduced.
- Truck shell: ModMode generated prototype, built from photos of the owner's
  truck. Prototype only — parts shown are visual previews, not fitment
  guarantees.

## Run locally

Any static server, e.g. `python3 -m http.server` then open the page.
Three.js (MIT) is vendored under `vendor/`; no CDN needed.

## Real scan assets (for Claude / Spark splat work)
- `assets/scaniverse-4runner.glb` (13.4 MB) — Dallas's own Scaniverse mesh export of his white 2024 Toyota 4Runner SR5. Real scan, metric-accurate; glasshouse/roof holes from sun on white paint/glass.
- `assets/da3-gsplat-4runner.ply` (11.9 MB, 175,518 Gaussians, binary PLY with f_dc/opacity/scale/rot) — DA3 gsplat derived from the scan/photos. Fuzzy dead-end quality, but a real splat file to load/animate.
- No Scaniverse SPZ/PLY splat export exists yet; a fresh Scaniverse Classic Splat capture (shade, two orbits) would replace these.

Sketchfab CC BY parts/vehicles: see `assets/sketchfab/CREDITS.md` for authors, licenses, sources.
## Live website

**https://opensourcerulesz.github.io/modmode-app/** — orbit the eye-pick 4Runner and Sketchfab CC BY models, try bumpers/rack/wheels/grille/skid/paint, itemized quote. Credits: `assets/sketchfab/CREDITS.md`.
