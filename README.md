<div align="center">

# Glass Coffee Co. 🌟

**Premium one-page website** for a specialty coffee brand — "Crafted in Silence, Brewed to Perfection"

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript)
![Three.js](https://img.shields.io/badge/Three.js-r160-000000?style=flat-square&logo=three.js)
![WebGL](https://img.shields.io/badge/WebGL-3D-990000?style=flat-square&logo=webgl)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

---

Premium one-page website for a specialty coffee brand — "Crafted in Silence, Brewed to Perfection".
Dark frosted-glass (glassmorphism) UI with a real-time 3D coffee bean rendered in WebGL (Three.js).

## ✨ Features

- **3D procedural coffee bean** — authentic elliptical shape, pinched tapered tips and the
  iconic central Arabica crease, built from a custom parametric geometry (Three.js via CDN).
- **Glassmorphism UI** — frosted-glass cards, cursor-following sheen highlights, gold/cream palette.
- **Performance-first** — the WebGL render loop fully pauses when idle/hidden and caps device
  pixel ratio, keeping the backdrop cheap on low-end devices.
- **Signature Roasts menu** — filtering tabs (All / Espresso Bar / Cold Brews / Artisanal Tea).
- **Quick View modal** — tasting notes, origin, caffeine strength and nutrition per cup.
- **Coffee Builder** — pick origin, roast, milk base and flavor shot with a live cup preview
  and instant price calculation.
- **RU / EN language switch** — one-click toggle, preference saved in `localStorage`, with an
  animated stat counters and scroll-spy navigation.

## 🧰 Stack

- 100% static: semantic HTML5 + modular CSS3 + vanilla ES6+ JavaScript.
- [Three.js r160](https://unpkg.com/three@0.160.0/build/three.module.js) via CDN for the 3D scene.
- Google Fonts: Cormorant Garamond + Manrope.

## 🚀 Run locally

```bash
# run a simple static server from the project folder (Python)
python -m http.server 8080
# open http://localhost:8080
```

No build step required — it's a single `index.html`.

## ☁️ Deploy to GitHub Pages

1. Push this repository to GitHub.
2. In the repo → **Settings → Pages** → Source: *Deploy from a branch* → select the `main` branch, folder `/ (root)`.
3. The site publishes to `https://<your-username>.github.io/<repo-name>/`.

---

© 2026 Glass Coffee Co. — Crafted in silence.