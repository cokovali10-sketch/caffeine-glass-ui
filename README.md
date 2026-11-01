<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:38bdf8,100:a78bfa&height=160&section=header&text=caffeine-glass-ui&fontSize=48&fontColor=ffffff&fontAlignY=38&animation=fadeIn" alt="header" />

</div>

<div align="center">

# ☕ Glass Coffee Co.

**Premium one-page coffee studio with real-time 3D WebGL rendering**

Crafted in Silence, Brewed to Perfection

[![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=flat&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=flat&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E.svg?style=flat&logo=javascript&logoColor=black)](#)
[![Three.js](https://img.shields.io/badge/Three.js-black?style=flat&logo=three.js&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

</div>

---

## Overview

Glass Coffee Co. is a single-page specialty coffee brand website featuring a **real-time 3D procedural coffee bean** rendered in WebGL. The entire UI is built on a **glassmorphism design system** — frosted-glass cards, cursor-following sheen highlights, and a warm gold/cream palette — with zero build tools required.

## Features

### 3D WebGL Scene
- **Procedural coffee bean geometry** — custom parametric mesh with authentic elliptical shape, pinched tapered tips, and the iconic central Arabica crease
- Built with [Three.js r160](https://threejs.org/) via CDN — no bundler, no npm
- Performance-aware render loop that **fully pauses when idle or hidden** and caps device pixel ratio for low-end devices

### Glassmorphism UI
- Frosted-glass cards with `backdrop-filter` blur
- Cursor-following sheen highlights on interactive elements
- Gold/cream color palette with smooth transitions

### Coffee Menu
- **Signature Roasts** — filterable tabs (All / Espresso Bar / Cold Brews / Artisanal Tea)
- **Quick View modal** — tasting notes, origin, caffeine strength, and nutrition per cup

### Coffee Builder
- Pick origin, roast level, milk base, and flavor shot
- Live cup preview with instant price calculation

### Internationalization
- One-click **RU / EN language toggle**
- Preference persisted in `localStorage`
- Animated stat counters and scroll-spy navigation

## Architecture

```
caffeine-glass-ui/
├── index.html          Single-page application entry point
├── README.md
└── .github/workflows/
    └── ci.yml          GitHub Pages deployment
```

Everything lives in a single `index.html` — semantic HTML5, modular CSS3, and vanilla ES6+ JavaScript. Three.js is loaded from CDN for the 3D scene.

## Getting Started

### Prerequisites

Any modern browser with WebGL support. No Node.js or build tools required.

### Run Locally

```bash
# Python (any version)
python -m http.server 8080

# Or Node.js
npx serve .

# Then open http://localhost:8080
```

### Deploy to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages → Source**: *Deploy from a branch*
3. Select the `main` branch, folder `/ (root)`
4. Your site publishes to `https://<username>.github.io/<repo-name>/`

## Tech Stack

| Layer    | Technology                          |
| -------- | ----------------------------------- |
| Markup   | Semantic HTML5                      |
| Styles   | Modular CSS3 (glassmorphism)        |
| Logic    | Vanilla ES6+ JavaScript             |
| 3D       | Three.js r160 (CDN)                 |
| Fonts    | Cormorant Garamond + Manrope        |

## Performance

- Render loop pauses via `requestAnimationFrame` cancellation when tab is hidden
- Device pixel ratio capped to prevent GPU overload on high-DPI screens
- No external API calls — fully offline-capable after first load
- Single file, zero dependencies, instant load

## License

MIT © 2026 Glass Coffee Co.
