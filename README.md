# Fog Vision

One tap fog enhancement camera. Press **Remove Fog** — the camera turns on and real dehazing runs on the live view. Press again to see the original. You can also try it on a photo.

**Live:** https://vanshkesar23.github.io/fog-vision/

## How it works

v2 uses the **Dark Channel Prior** dehazing algorithm with guided-filter transmission refinement, implemented in WebGL2 shaders — no server, everything runs on the phone.

Fog follows `I = J·t + A·(1−t)`: the scene `J` is blended toward the airlight colour `A` by a depth-dependent transmission `t`. The app estimates `A` from the brightest dark-channel pixels (smoothed over time to avoid flicker), estimates `t` per pixel at quarter resolution, refines it with an edge-aware guided filter (no halos), then inverts the model at full resolution with sky/white protection and gentle saturation/gamma correction. If WebGL2 is unavailable it falls back to a contrast filter.

It reduces the fog veil and restores contrast — it cannot see through fog or reveal hidden vehicles.

- Single button UI, no modes or sliders
- Live rear camera via `getUserMedia` (needs HTTPS — GitHub Pages provides it), processed at up to 720p
- Built-in foggy demo scene + photo upload, so the effect is visible without a camera
- If camera permission is denied, the demo still shows the dehazing

## Safety

Enhancement only. Do not use while driving — passenger seat or parked only.

Built by Vansh Kesar.
