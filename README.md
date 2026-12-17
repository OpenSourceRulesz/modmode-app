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
