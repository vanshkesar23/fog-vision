# Fog Vision

A small web app that enhances the contrast of a camera feed (or an uploaded
photo/video) so lane markings, lights and edges stand out better in foggy,
low-visibility scenes.

**Built by Vansh Kesar** — B.Tech AI student at SRMIST, web developer at CODENEX CLUB.

> **Honest note:** this is *not* AI and it does *not* remove fog. It only
> stretches the contrast of what the camera already sees. It cannot reveal
> anything hidden behind fog, and it must **never be used while driving**.
> Test it indoors, as a passenger, or with an uploaded photo.

## Features

- **Live camera** (`getUserMedia`, rear camera preferred) with the filter
  applied in real time.
- **Modes** — Normal, Light Fog, Dense Fog, Lane Assist, Night Boost.
  Each mode is a preset of contrast / brightness / saturation / sharpness.
- **Manual sliders** for contrast, brightness, saturation and sharpness.
  Choosing a mode sets the sliders; moving a slider switches to custom values.
- **Hold to see original** — press and hold to compare before/after.
- **Demo scene** — a foggy night road drawn on canvas (no external image),
  so the effect is visible immediately without camera permission.
- **Upload a photo or video** and apply the same filters — useful for safe
  indoor testing and demos.
- Friendly handling of denied camera permission, stop-camera and fullscreen
  buttons, labelled controls, ≥44px touch targets, phone-first layout.

## How it works

Fog is made of tiny water droplets in the air. Light from headlights and
street lights scatters off those droplets, which lays a pale white veil over
the whole scene. Blacks turn grey, whites turn grey — in other words, the
image loses **contrast**, and distant detail washes out.

Fog Vision fights exactly that veil, using standard image adjustments:

| Adjustment | What it does here |
|---|---|
| **Contrast ↑** | Pushes greys back toward black and white, so lane lines and edges separate from the fog veil again. This does most of the work. |
| **Brightness ↓** (fog modes) | Dims the bright fog veil so it stops overpowering darker detail. Night Boost does the opposite for very dark scenes. |
| **Saturation ↑** | Deepens colours so lights and signs stand apart from the grey fog. Lane Assist *lowers* saturation instead, so shape/edges matter more than colour. |
| **Sharpness ↑** | A convolution (sharpen) kernel via an SVG `feConvolveMatrix` filter emphasises edges — lane markings, sign borders, reflectors. |

Implementation notes:

- Single `index.html` file, no build step, no dependencies.
- The filter is a CSS `filter` string (`contrast() brightness() saturate()`)
  plus the SVG sharpen filter when sharpness > 0, applied directly to the
  `<video>` / `<img>` / `<canvas>` element, so it runs on the GPU compositor
  and stays smooth on phones.
- Camera access requires HTTPS (or `localhost`) — that is a browser rule,
  not an app limitation. On GitHub Pages it works because Pages serves HTTPS.

## Limitations (read this before believing the demo)

- It can only clarify what the camera **already captured**. A vehicle hidden
  by fog stays hidden — no filter can invent pixels that never arrived.
- Strong contrast also amplifies noise and can clip bright lights to white.
- Phone screens are hard to read in glare, and looking at a screen while
  driving is dangerous. This is a learning/demo project, not a driving aid.

## Future scope

- **Real dehazing** — classical algorithms such as the Dark Channel Prior
  estimate the fog layer itself and subtract it, instead of just stretching
  contrast. That is the natural next step, and it connects directly to
  computer vision.
- **AI dehazing models** (e.g. lightweight CNNs) running on-device.
- Lane detection overlay (edge detection + line fitting) for a true
  "Lane Assist".
- Before/after split view and saving an enhanced snapshot.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

Camera mode needs HTTPS or `localhost`; the demo scene and uploads work
anywhere, including straight from the file.
