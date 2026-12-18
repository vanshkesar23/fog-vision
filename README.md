# Fog Vision

One tap fog-clearing camera filter. Press **Fog Hatao** — the camera turns on and a strong contrast + sharpening filter makes lane markings and road edges clearer in fog. Press again to see the original.

**Live:** https://vanshkesar23.github.io/fog-vision/

## How it works

Fog scatters light and creates a white veil that kills contrast. The filter reverses that: contrast up, brightness down, saturation up, plus a real sharpening pass (SVG `feConvolveMatrix`). It enhances what the camera already sees — it cannot see through fog or reveal hidden vehicles.

- Single button UI, no modes or sliders
- Live rear camera via `getUserMedia` (needs HTTPS — GitHub Pages provides it)
- Built-in foggy demo scene so the effect is visible without a camera
- If camera permission is denied, the demo still shows the filter

## Safety

Contrast enhancement only. Do not use while driving — passenger seat or parked only.

Built by Vansh Kesar.
