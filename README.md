# Particle Universe · 5000

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Three.js](https://img.shields.io/badge/Three.js-r160-blue.svg)](https://threejs.org)
[![Single File](https://img.shields.io/badge/Single%20File-HTML-orange.svg)]()

> Five thousand luminous dots, ten morphing 3D shapes, comet trails, swarm behavior, and gravity wells you place with your finger. **One HTML file. No build step.**

![Hero — drop a screenshot here, or replace this line with `![](docs/hero.png)` once you have one](https://placehold.co/1200x600/04060e/7ec8ff?text=Hero+shot:+sphere+%C2%B7+cosmic+%C2%B7+5%2C000+particles)

## Quick start

You need either Node.js **or** Python. Both are free.

```bash
git clone https://github.com/Ran-git-hub/particle-sphere-3d.git
cd particle-sphere-3d
node serve.js            # any static server works; alternatives below
```

Then open localhost in a modern browser (Chrome, Edge, Firefox, Safari ≥ 16).

### Other ways to run the server

```bash
# Python (built-in on most systems)
python -m http.server 8765

# Anything that serves static files
npx serve .
ruby -run -e httpd . -p 8765
```

> ⚠️ **Do not open `index.html` directly from the file manager.** Browsers block ES-module imports from `https://…` CDNs when the page is loaded over `file://`, which produces a black screen. A local HTTP origin fixes this — see [Troubleshooting](#troubleshooting).

## Features

- **5,000 GPU particles** rendered with a custom shader, additive blending, and `UnrealBloomPass` glow
- **10 morphing shapes**: Sphere · Galaxy · Helix · Cube · Torus · Heart · Octahedron · Pyramid · Infinity (lemniscate) · Möbius strip — ease-out cubic interpolation between any two
- **4 themes**: Cosmic · Lava · Aurora · Mono — tinting by position, velocity, or time so streaks read as a different hue from resting blobs
- **6-frame comet trails** with captured-at-emission colors: as a particle moves through different regions of a theme, the trail records a color journey
- **Click-to-place gravity wells** — drop a persistent attractor on the canvas; particles stream toward it. Up to 12 simultaneous. Click again on one to remove it. `X` to clear all.
- **Boids swarm** — Reynolds three-rule flocking (separation · alignment · cohesion) with a 12³ spatial hash so neighbor search stays O(N)
- **Audio reactivity** — feed it the microphone or a looping audio file. Bass pushes particles outward, mids stiffen the springs, treble boosts the bloom, and bass beats fire shockwaves. Auto-Morph switches shape every 8 beats.
- **Shockwave**, **auto-demo cycle**, **hard reset** — actions and toggles mapped to toolbar buttons and keyboard. Reset zeroes velocities, drops boids/attractors, stops audio and Auto-Morph, and snaps back to the sphere.

## Controls

### Pointer
| Action | How |
|---|---|
| Orbit camera | drag the canvas |
| Drop / remove a gravity pin | single-click on the canvas (under 6 px of movement; otherwise it's a drag) |
| Repel temporarily | right-click and hold (releases on mouse-up) |
| Fire a shockwave | `Space`, or the Shockwave button |

### Toolbar (bottom of screen — grouped by accent color)
| Group | Buttons |
|---|---|
| **◇ Shape** | Sphere · Galaxy · Helix · Cube · Torus · Heart · Octa · Pyramid · Infinity · Möbius |
| **⌖ Mode** | Attract / Repel |
| **◈ Theme** | Cosmic · Lava · Aurora · Mono |
| **◐ Toggle** | Flock (boids) · Auto (demo cycle) |
| **♪ Audio** | Mic · File (click again to stop) · Auto-Morph |
| **⊕ Action** | Shockwave · Pins (clear) · Reset |

### Keyboard
| Key | Action |
|---|---|
| `0`–`9` | switch to shape index N |
| `T` | cycle theme |
| `A` | toggle attract / repel |
| `B` | toggle flock |
| `Space` | fire shockwave |
| `X` | clear all pins |
| `R` | reset everything to the sphere |
| `←` / `→` | step backward / forward through shapes |

Every shortcut except `B` also stops Auto-demo, like its toolbar button. Shortcuts are ignored while Cmd / Ctrl / Alt is held.

## How it works

### Render pipeline
```
particlesScene  →  RenderPass  →  UnrealBloomPass  →  OutputPass
   (no bg)                                ↑
                                  HalfFloat render target
```
`EffectComposer` is constructed with a `WebGLRenderTarget(HalfFloatType)`, so bright additive particles don't clip at 1.0 — UnrealBloomPass can pull them properly into the glow.

### Comet trails (no FBO accumulator)
Each particle is rendered as **6 sibling points** at successive frames, sharing attributes through a `BufferGeometry`. Per frame:

```js
shiftTrails()    // rolls positions AND colors one slot toward the tail,
                 // writes current position + current theme color into slot 0
updateColors()   // writes ONLY slot 0; older slots retain captured colors
```

This is GPU-only — no ping-pong RT, no `TexturePass` quirks, and the captured-time colors produce a beautiful "color journey" effect as particles cross regions.

### Physics
One pass over the particle array, substepped at fixed 1/60 s:
1. Spring back to the shape's `home` (whichever shape is currently morphing toward)
2. Mouse attract / repel (Gaussian falloff, same σ/strength reused for pinned attractors)
3. Hard reset force? (skip — only fires on `R`)
4. Damping + Euler integration

`Boids` is layered on top with a fresh spatial hash each substep.

### Boids spatial hash
A 12×12×12 grid covering ±SPHERE_R × 1.3. Each cell has a linked list of particle indices (`cellHead[]` + `nextInCell[]`). For each particle, walk the 27 surrounding cells; for each neighbor inside `NEIGHBOR_RADIUS`, accumulate separation (1/d² repel), alignment, and cohesion. Brings the naive O(N²) down to ≈ O(N).

## File layout

```
particle-sphere-3d/
├── index.html     ← the entire app (~1,700 lines, inline CSS + JS + shaders)
├── serve.js       ← 37-line zero-dependency Node static server
├── README.md
├── LICENSE
└── .gitignore
```

No `node_modules`, no `package.json`, no build pipeline.

## Troubleshooting

### 🖤 I see only the toolbar and title, but no particles
The script crashed. Open DevTools (F12) → Console tab — paste the error here. Most common cause: **you opened `index.html` directly via `file://`**. Use a local HTTP server instead (see [Quick start](#quick-start)).

### ⚡ Particles are visible but the toolbar doesn't respond
Likely the script crashed **after** the scene initialized but before binding the buttons. Check Console; this was a real bug in earlier iterations of this project (a `const particlesScene` was being referenced before it was declared — fixed since).

### 🐢 It's choppy / low FPS
- The first few frames after a shape switch are the heaviest (5000 morph updates). After it settles, the demo runs at 60 fps on integrated GPUs.
- Turn off **Flock** if you don't need the boids (biggest single cost).
- Bloom on a HalfFloat RT is more expensive than LDR; lowering `bloomPass.strength` and `radius` in `index.html` cuts cost.

### 📱 Mobile / touch
Tap detects gravity wells with `< 6 px` of movement. Pinch-to-zoom and orbit-drag on touch screens work through `OrbitControls`. Performance on phones is acceptable but the comet tails drop in quality.

## Roadmap

Explored directions, ranked by visual payoff per unit of work:

- [x] **Audio reactivity** — mic or audio file, FFT into bass/mid/treble bands, push particles on the kick and boost bloom on the highs
- [ ] **Screenshot export** — one-button PNG export of the current canvas (`renderer.domElement.toBlob`)
- [ ] **URL hash state** — encode current shape / theme / boids / camera into the URL so a link replays the exact scene
- [ ] **Speed-stretched Points** — extend `gl_PointSize` along velocity for proper motion-blur streaks
- [ ] **Custom palette picker** — UI to compose a theme from two color stops
- [ ] **Background nebula layer** — distant slow-drifting particles for depth

## License

[MIT](./LICENSE) — do whatever you want, attribution appreciated.

## Acknowledgments

- [Three.js](https://threejs.org/) — the engine
- [Lenny's Podcast](https://www.lennysnewsletter.com/) — inspiration for "demo as exhibit" framing
- All open-source patterns along the way: Fibonacci-sphere distribution, Gaussian force fields, Reynolds boids, persistence-of-vision trails
