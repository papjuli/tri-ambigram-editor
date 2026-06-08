# Tri-Ambigram Editor

An interactive web tool for designing **3D shapes from three orthogonal silhouettes**. Draw a black-and-white silhouette on each of three canvases — one per axis (X / Y / Z) — and the editor reconstructs and renders the 3D voxel shape whose shadows match all three drawings.

It also tells you whether your three drawings are *mutually consistent*: that is, whether a single solid actually exists that casts exactly those three shadows. This is the "tri-ambigram" constraint — a shape that reads as a different image from each of three directions.

## Live demo

Try it out here: **https://papjuli.github.io/tri-ambigram-editor/**.  (Or download and open `index.html` in any modern browser — there's no build step.)

## How it works

- Each canvas is an **orthographic projection** (shadow) along one axis:
  - **Projection along X** — horizontal: Y, vertical: Z
  - **Projection along Y** — horizontal: X, vertical: Z
  - **Projection along Z** — horizontal: X, vertical: Y
- The 3D model is the **intersection of the three extruded silhouettes** — the largest voxel set consistent with all three drawings.
- After each edit, the tool **validates** every painted pixel: if a pixel can't be realized by any voxel that also satisfies the other two projections, it's flagged in **red**. When nothing is red, a 3D shape with *exactly* those three projections is guaranteed to exist.

## Usage

| Action | How |
| --- | --- |
| Paint | Left-click + drag on a canvas |
| Erase | Right-click + drag (or Shift + drag) |
| Validate & render | Click **Check & render**, or just release the mouse |
| Orbit / pan / zoom 3D view | Drag / right-drag / scroll |

Other controls:
- **Grid size** — switch between 8 / 16 / 24 / 32 resolution
- **Clear all** / **Fill all** — reset or fill every canvas
- **Clear** / **Invert** — per-canvas
- **Demo: 3-axis cross** — loads a valid sample (three orthogonal beams sharing the center)
- **Show projection silhouettes** — overlay the colored shadows on the 3D bounding cube

## Tech

Single self-contained `index.html`, no dependencies to install. 3D rendering uses [three.js](https://threejs.org/) (v0.160.0) loaded from a CDN via an import map.
