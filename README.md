# kodtodya — Avadhut Lele Portfolio
### Principal Software Engineer · Distributed Systems · GenAI · Cloud-Native

A cinematic, immersive single-file portfolio website with:
- **Three.js 3D distributed topology** hero with animated service nodes, edge streams, and particle clouds
- **Real-time system design flow canvas** — 5 interactive architecture patterns (EDA, CQRS, Saga, Outbox, Resilience)
- **RAG pipeline visualization** — animated GenAI architecture diagram
- **Skills constellation** — interactive node graph of technology ecosystem
- **Terminal contact panel** — animated typewriter terminal
- **HUD metrics** — animated system telemetry overlay
- Scroll-linked reveals, custom cursor, glassmorphism throughout

---

## 🚀 Deploy (GitHub Pages)

```bash
# 1. Clone or copy index.html into your repo root
cp index.html /path/to/your/repo/

# 2. Push to GitHub
git add index.html
git commit -m "feat: immersive portfolio"
git push origin main

# 3. Enable GitHub Pages (Settings → Pages → Source: main / root)
```

Your site will be live at: `https://kodtodya.github.io`

---

## 🛠 Customization

All content is in `index.html`. Key sections to update:

| Section | What to edit |
|---|---|
| **Hero** | Name, role, keywords in `.hero-rotate-items` |
| **About** | Philosophy items, stat numbers |
| **Experience** | `.exp-item` blocks |
| **Projects** | `.project-card` blocks |
| **System Design** | Pattern nodes in `patterns[]` JS array |
| **GenAI** | Stage nodes in `stages[]` JS array |
| **Blog** | `.blog-card` links and text |
| **Contact** | Terminal lines in `lines[]` JS array, contact links |

---

## 📐 Architecture

```
index.html (self-contained)
├── CSS Variables (design tokens)
├── Three.js Hero Scene
│   ├── Particle cloud (2000 pts)
│   ├── Service node icosahedra (9 nodes)
│   ├── Edge connection lines
│   └── Stream particle animation
├── Flow Canvas (system design patterns)
├── GenAI Pipeline Canvas
├── Skills Constellation Canvas
└── Terminal typewriter
```

**External deps (CDN):**
- `three.js r128` — 3D scene
- Google Fonts — Syne + JetBrains Mono + Outfit

Zero build step. Zero npm. Deploys anywhere static HTML is served.

---

## ⚡ Performance Notes

- Pixel ratio capped at 1.5 for non-retina performance
- Background particle drift updates every 4 particles per frame
- Canvas canvases use `requestAnimationFrame` with single scene
- All animations are GPU-composited (transform/opacity only for DOM)
- Fonts preloaded via Google Fonts `display=swap`

---

Built for `kodtodya.github.io` · Avadhut Lele · Pune, India
