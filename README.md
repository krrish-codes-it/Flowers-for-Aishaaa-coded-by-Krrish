<div align="center">

# 🌸 Flowers-for-Aishaaa-coded-by-Krrish

**3D Parametric Botanical Oriental Lily Bouquet in Neon Purple & Electric Violet — Python (`OpenCV` + `NumPy`) & Zero-Lag Mobile WebGL Edition with Auto-Playing Background Audio.**

[![Live on Vercel](https://img.shields.io/badge/Live%20Website-Vercel-ff0065?style=for-the-badge&logo=vercel&logoColor=white)](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
[![Python OpenCV](https://img.shields.io/badge/Python-OpenCV%20%2B%20NumPy-6ee787?style=for-the-badge&logo=python&logoColor=white)](python/errorythm_lily_neon_purple.py)
[![Audio Track](https://img.shields.io/badge/Audio-Chalre%20Chalre%20Waal-f755a8?style=for-the-badge&logo=soundcharts&logoColor=white)](audio/chalre-chalre-waal.mp3)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Flowers--for--Aishaaa--coded--by--Krrish-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-krrish)

<br/>

<img src="preview.png" alt="Flowers for Aishaaa Neon Purple Lily Bouquet Preview" width="360" style="border-radius: 12px; box-shadow: 0 0 24px rgba(255, 0, 101, 0.4);" />

---

### 🔗 Live Deployment & Repository Links
- **Live Website (Vercel):** [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
- **Vercel Project:** [https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish](https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish)
- **GitHub Repository:** [https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish)

</div>

---

## ✨ Overview

**Flowers-for-Aishaaa-coded-by-Krrish** is a bespoke generative 3D botanical artwork coded for Aisha by Krrish. It renders a full 3D bouquet of **Oriental Lilies (`Lilium orientalis`)** in an electric neon purple, deep plum, and glowing magenta visual theme:

- **3 Blooming Oriental Lilies:** Hero Center-Right (*Stargazer*), Hero Upper-Left (*Soft-Rose*), and Lower Trumpet (*Blush-Ivory*) with recurved tepals, furrowed midribs, and natural marginal ruffling.
- **2 Botanical Lily Buds:** Crown Apex & Right Flank with tapering lanceolate sheaths.
- **Vascular Stems & Foliage:** 3 arching tubular stems, 5 branching pedicels, and 15 whorled leaves with parallel venation and natural arch drop.
- **Botanical Micro-Structure:** Raised 3D papillae spots on inner petal blades, 6 versatile stamens with golden pollen-dusted anthers, and central 3-lobed stigma.
- **Wireframe Blueprint to Velvet Surface:** Progressive stage animation where glowing isoline blueprints morph into illuminated 3D petals.
- **Interactive 3D Orbit:** Drag to rotate in 3D around any angle with natural damping and smooth automatic turntable rotation when idle.
- **Romantic Dedication Overlay:**
  > *"For, MY MY MY MERI PYAARI AISHAAA — With All The Love From Your's KRRISH"*
- **Instant Background Audio:** Seamless automatic playback of the acoustic song *Chalre Chalre Waal* with silent browser autoplay unlock.

---

## ⚡ Mobile Zero-Lag Engineering

- **GPU-Accelerated WebGL Engine:** Built with Three.js rendering via hardware shaders on the device GPU, keeping CPU utilization under 5%.
- **Adaptive Mobile Scaling:** Automatically caps device pixel ratio (`1.5×` on phones) so mobile GPUs are never overburdened rendering 4K buffers on small screens.
- **Zero-Allocation Animation Loop:** No geometry or object garbage collection during `requestAnimationFrame`—running at a solid **60 to 120 FPS**.
- **Touch-Locked Viewport:** `100dvh`, `overflow: hidden`, `overscroll-behavior: none`, `touch-action: none` to eliminate rubber-band bounce, scroll freeze, and layout shifts.
- **Battery & Lifecycle Awareness:** Automatically pauses the render loop and audio when the browser tab is hidden or phone screen is locked (`visibilitychange`).

---

## 🗂️ Repository Structure

```text
Flowers-for-Aishaaa-coded-by-Krrish/
├── index.html                           # Zero-lag 3D WebGL Neon Purple Lily website
├── audio/
│   └── chalre-chalre-waal.mp3           # Background acoustic song (Chalre Chalre Waal)
├── js/
│   └── three.min.js                     # Edge-cached Three.js library
├── python/
│   ├── errorythm_lily_neon_purple.py   # Full 3D Python OpenCV/FFmpeg generator
│   ├── lilyum.py                       # Pointillism Lily Python Pygame script
│   └── requirements.txt                # Python dependencies (numpy, opencv-python, pygame)
├── preview.png                          # Botanical specimen render preview
├── vercel.json                          # Edge caching headers
├── .vercelignore                        # Deployment configuration
├── .gitignore                           # Git ignores
└── README.md                            # Documentation, roadmap & live links
```

---

## 🗺️ Project Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Parametric 3D Geometry\n(Stems, 15 Leaves, 3 Lilies, 2 Buds)"] --> P2["Phase 2: Neon Purple Color Grading\n(6-Stop Palette + Electric Violet Glow)"]
    P2 --> P3["Phase 3: Zero-Lag WebGL Engine\n(Three.js + 60 FPS Mobile Touch)"]
    P3 --> P4["Phase 4: Instant Background Audio\n(Chalre Chalre Waal + Autoplay Unlock)"]
    P4 --> P5["Phase 5: Vercel Live Deployment\n(flowers-for-aishaaa-coded-by-krrish)"]
```

---

## 🚀 Quick Start

### 1. Run in Browser
Visit [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app) or open [`index.html`](index.html).
- **Drag / Swipe:** Orbit the 3D bouquet in 3D
- **Pinch / Wheel:** Zoom in and out
- **Replay button / `R` key:** Replay the 13s bloom animation from Stage 01
- **Sound button / `Space` key:** Toggle audio or pause animation

### 2. Run the Python Script
```bash
git clone https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish.git
cd Flowers-for-Aishaaa-coded-by-Krrish

python3 -m venv .venv
source .venv/bin/activate
pip install -r python/requirements.txt

# Render complete 1080x1920 30FPS MP4 video:
python python/errorythm_lily_neon_purple.py

# Or render quick preview keyframe images:
python python/errorythm_lily_neon_purple.py --preview
```

---

<div align="center">
  Coded with all the love by Krrish • Live at <a href="https://flowers-for-aishaaa-coded-by-krrish.vercel.app">flowers-for-aishaaa-coded-by-krrish.vercel.app</a>
</div>
