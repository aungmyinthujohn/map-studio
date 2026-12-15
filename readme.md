# Map Studio

A single-file, browser-based 3D map animation and motion-design studio built with **MapLibre GL JS**, **Three.js**, and **WebCodecs / mp4-muxer**. Create cinematic camera orbits, OSRM road-snapped routes with 3D vehicles, animated node-link arcs, and custom pins—then export directly to MP4, PNG sequences, SVG, or camera JSON.

**[Live Demo](https://aungmyinthujohn.github.io/map-studio/)**



---

## Features

- **Multi-Source Basemaps & Overlays**
  - Switch between **Vector Studio (Editable)**, **OpenStreetMap**, **Google Maps (Road)**, **Google Maps (Hybrid)**, **Google Earth**, and **Satellite Imagery**.
  - Layer overlays with adjustable opacity, color filters (Original, Inverted, Monochrome Dark/Light, Custom), and granular label/layer toggles (Land, Streets, Highways, Shields, Buildings, Water, Parks, POIs, and Multilingual EN/MY labels).
- **Road Routes & 3D Vehicles**
  - Automatically calculate real driving routes between pins using OSRM (`Build Road Route`), or animate direct/arc travel paths.
  - Attach a 3D vehicle (built-in 3D car or custom `.GLB` / `.GLTF` / `.OBJ` / `.FBX` models) with adjustable scale, heading follow, and line reveal.
- **Node-Link Flow Animations**
  - Connect pins with animated dashed or glowing 3D arc chains (`chain` / `hub` modes) and customizable stroke, curve, and glow.
- **Custom Pins & 3D Models**
  - Place styled pins with custom icons, side images, typography, reveal animations (`pop`, route-synced), or custom 3D pin models.
- **Keyframe Timeline & Camera Presets**
  - Multi-track keyframe timeline (`Camera` and `Pins` layers) with Bezier/Catmull-Rom interpolation, custom easing curves, and one-click presets (`360° Orbit`, `Spiral Dive`, `Dolly Zoom`, `Flyover`, etc.).
- **Built-In Yangon Showcase Example**
  - Loads once on first startup and can be reopened anytime via **File > Example File**, demonstrating a Google Maps Road tour across Yangon with an animated route, 3D car, node-link arcs, and 360° camera orbit.
- **Zero-Backend Export**
  - **Render MP4 Video** (hardware-accelerated via `mp4-muxer`)
  - **PNG Sequence (.ZIP)**
  - **Export PNG** & **Export Vector SVG**
  - **Camera & Pin JSON** for 3D/compositing pipelines
  - Project Save/Load (`.json`) with automatic `localStorage` persistence.

---

## Quick Start

1. Open the **[Live Demo](https://aungmyinthujohn.github.io/map-studio/)**, or clone this repository and open `index.html` in any modern Chromium-based browser.
2. Explore the built-in **Yangon Showcase** (reopen anytime from **File > Example File**).
3. Click **Map** / **Pins** / **Camera** / **Export** in the left inspector to customize basemaps, place pins, animate routes, keyframe camera moves, and render MP4s.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause timeline |
| `K` | Add / Update camera keyframe at playhead |
| `Shift + K` | Add pin appear keyframe |
| `P` | Toggle Pin placement mode |
| `B` | Toggle 3D Buildings |
| `H` | Hide / Show UI |
| `←` / `→` | Step 1 frame (`Shift` for 30 frames) |
| `,` / `.` | Jump to previous / next keyframe |
| `Ctrl/Cmd + S` | Save project JSON |
| `Ctrl/Cmd + O` | Open project JSON |
| `Ctrl/Cmd + Z` / `Y` | Undo / Redo |
| `?` | Toggle shortcuts modal |

---

## Tech Stack

- [MapLibre GL JS 5.3.0](https://www.google.com/search?q=https%3A%2F%2Fmaplibre.org%2F) — Vector/raster 3D map rendering & terrain
- [Three.js 0.147.0](https://www.google.com/search?q=https%3A%2F%2Fthreejs.org%2F) — 3D vehicle & GLB/GLTF/OBJ/FBX model rendering
- [mp4-muxer 5.1.3](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FVanilagy%2Fmp4-muxer) — In-browser MP4 video encoding
- [OSRM](https://www.google.com/search?q=https%3A%2F%2Fproject-osrm.org%2F) — Road-network routing between pins

---

## License

MIT License — feel free to use, modify, and share.
