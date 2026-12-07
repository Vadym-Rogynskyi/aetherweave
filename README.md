# Aetherweave

**Living Knowledge Constellation**

An interactive, generative 3D spatial archive of interconnected ideas, systems, and futures.

Built as a pure client-side experience with Three.js. No build step. Instant load. Designed for high-end demonstration on LinkedIn and Handshake.

## Experience

- Drag to orbit the constellation
- Click any node to reveal its concept
- Scroll to zoom
- Auto-rotate (toggleable)
- Procedural starfield, breathing nodes, pulsing connections, soft bloom

## Concepts

Twelve domains of emerging thought:

Spatial Computing · Complex Emergence · Regenerative Systems · Collective Memory · Distributed Agency · Extended Perception · Living Narrative · Phase Thresholds · Digital Craft · Deep Time · Relational Space · Productive Absence

## Tech

- Three.js (r170) via CDN + import maps
- OrbitControls + EffectComposer + UnrealBloomPass
- Fibonacci sphere distribution for node placement
- Custom materials, emissive glow, subtle physics-like breathing
- Fully responsive, high-DPI aware

## Run locally

```bash
npx serve .
# or
python -m http.server 8000
```

Open `http://localhost:8000`

## Deploy

Drop the folder on Vercel, Netlify, GitHub Pages, or any static host. Zero configuration.

---

Created as a demonstration of spatial interface design and generative systems thinking.
