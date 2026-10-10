# Particle Universe · 5000

An interactive gallery of **5,000 luminous particles** forming ten morphing 3D shapes, with bloom-glow comet trails, swarm behavior, and click-to-place gravity wells.

![Hero shape: Sphere · theme: Cosmic]

## What it does

- **Ten shapes** — Sphere, Galaxy, Helix, Cube, Torus, Heart, Octahedron, Pyramid, Infinity (lemniscate), Möbius strip.
- **Four themes** — Cosmic, Lava, Aurora, Mono. Each theme tints by particle position and/or velocity, so fast streaks read as a different hue from resting blobs.
- **Comet trails** — every particle drags a 6-frame colored tail. The tail color is captured per-frame, so as a particle moves through different-colored regions of a theme, the trail records a "color journey".
- **Click-to-place gravity wells** — tap on the canvas to drop a persistent attractor that pulls particles forever (up to 12 simultaneous). Tap again on one to remove it.
- **Boids swarm** — toggle Reynolds three-rule flocking (separation / alignment / cohesion) and watch emergent schools form and dissolve around the attractors.
- **Shockwave** — a one-shot outward pulse that lets the spring forces snap everything back.
- **Audio reactivity** — feed it the microphone or a looping audio file. Bass pushes particles outward, mids stiffen the springs, treble boosts the bloom, and bass beats fire shockwaves. Auto-Morph switches shape every 8 beats.
- **Auto-demo mode** — sit back and let it cycle through shapes and themes.
- **Hard reset** — single click (or `R`) zeroes velocities, drops boids/attractors, stops audio and Auto-Morph, and snaps the formation back to the sphere instantly.

## Run it

Single file. No build step. Any static server works — pick whichever you have installed.

> Why a server? Browsers refuse ES-module imports from `https://...` when the document is loaded over `file://`, so double-clicking `index.html` produces a black screen. A local HTTP origin fixes that.

### Node (no install required — uses the included `serve.js`)

```bash
cd particle-sphere-3d
node serve.js
# visit http://127.0.0.1:8765/
```

### Python

```bash
cd particle-sphere-3d
python -m http.server 8765
# visit http://127.0.0.1:8765/
```

### Anything else

Any tool that serves static files from the project directory on a port will work (`npx serve`, `ruby -run -e httpd .`, `caddy file-server`, …).

## Controls

### Mouse / Touch

| Action | How |
|---|---|
| Orbit camera | drag the canvas |
| **Drop / remove a gravity pin** | single-click on the canvas (under 6px of movement, otherwise it counts as a drag) |
| Repel while holding | right-click and hold (temporary, releases on mouse-up) |
| Fire a shockwave | `Space`, or the Shockwave button |

### Toolbar buttons (bottom of screen, grouped by accent color)

- **Shape** ◇ — pick one of the 10 formations
- **Mode** ⌖ — Attract / Repel (what the cursor does while hovering)
- **Theme** ◈ — palette
- **Toggle** ◐ — Flock (boids) / Auto (demo cycle)
- **Audio** ♪ — Mic / File (click again to stop) / Auto-Morph
- **Action** ⊕ — Shockwave / Pins (clear all) / Reset

### Keyboard

| Key | Action |
|---|---|
| `0`–`9` | switch to shape index N |
| `T` | cycle theme |
| `A` | toggle attract / repel |
| `B` | toggle flock (boids) |
| `Space` | fire shockwave |
| `X` | clear all pins |
| `R` | reset everything to the sphere |
| `←` / `→` | step backward / forward through shapes |

Every shortcut except `B` also stops Auto-demo, like its toolbar button. Shortcuts are ignored while Cmd / Ctrl / Alt is held.

## How it works

- **Three.js r160** loaded via `<script type="importmap">` from jsDelivr — `npm install` is not required and there is no `package.json`.
- **HDR composer**: the `EffectComposer` is built with a `WebGLRenderTarget(HalfFloatType)`, so bright additive particles don't clip at 1.0 and UnrealBloomPass can pull them properly into the glow.
- **Comet trails**: each particle renders as six sibling points at successive frames. `shiftTrails()` rolls positions and colors every frame; `updateColors()` writes only the head slot, so older slots retain the colors they captured when they were the head — that's what produces the "color journey" along the tail.
- **Boids**: a 12×12×12 spatial-hash grid with linked-list per cell takes the per-frame neighbor search from O(N²) down to roughly O(N).
- **Persistent attractors**: the `attractorGroup` lives in the same `particlesScene` the particles do, so the attractor markers go through the same `RenderPass → Bloom → Output` chain and share the cinematic look.
- **Hard reset**: zero velocities, drop boids + attractor forces, snap `positions` and `homes` to the sphere, all in one frame.

Everything fits in **one HTML file** (~1,700 lines).

## License

MIT — see [`LICENSE`](LICENSE).
