<div align="center">

# 🌸 Flowers-for-Aishaaa-coded-by-Krrish

**Generative Pointillism Pink Lily Flower — Python (`NumPy` + `Pygame`) & Ultra-Optimized Zero-Lag Mobile Web Engine with Persistent Background Audio.**

[![Live on Vercel](https://img.shields.io/badge/Live%20Website-Vercel-ff5fa8?style=for-the-badge&logo=vercel&logoColor=white)](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
[![Python Script](https://img.shields.io/badge/Python-NumPy%20%2B%20Pygame-6ee787?style=for-the-badge&logo=python&logoColor=white)](python/lilyum.py)
[![Audio Track](https://img.shields.io/badge/Audio-Chalre%20Chalre%20Waal-f755a8?style=for-the-badge&logo=soundcharts&logoColor=white)](audio/chalre-chalre-waal.mp3)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Flowers--for--Aishaaa--coded--by--Krrish-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish)

<br/>

<img src="preview.png" alt="Flowers for Aishaaa Pointillism Lily Flower Preview" width="360" style="border-radius: 14px; box-shadow: 0 0 30px rgba(255, 95, 168, 0.45);" />

---

### 🔗 Live Deployment & Repository Links
- **Live Website (Vercel):** [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
- **Vercel Project:** [https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish](https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish)
- **GitHub Repository:** [https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish)

</div>

---

## ✨ Overview

**Flowers-for-Aishaaa-coded-by-Krrish** is a generative pointillism botanical artwork coded for Aisha by Krrish. Derived from the original mathematical model in [`python/lilyum.py`](python/lilyum.py) and visual design in [`python/lilyum_kod_gorselleri.pdf`](python/lilyum_kod_gorselleri.pdf), the work portrays a blooming pink lily through thousands of luminous stochastic pointillism particles:

- **Pure Minimal Aesthetics:** 100% clean canvas with zero text overlays, zero hud badges, and zero intrusive controls.
- **6 Curved 3D Petals:** Parametrically generated with 3 outer and 3 inner rotating petals, crimson/rose/gold freckles, and natural curling tips.
- **Botanical Heart:** 6 cream filaments with golden pollen anthers and a central pistil.
- **Vascular Stem & Leaves:** 4 organic arched leaves branching alternately from an emerald green stem with rhythmic gentle breeze sway.
- **Dusty Lavender Soil Mound:** Textured earthen mound grounding the base of the plant.
- **Celestial Stardust & Halo Rings:** 450 shimmering stardust points and counter-rotating elliptical halo rings enveloping the blossom.
- **Instant Background Music:** Auto-playing acoustic track *Chalre Chalre Waal* with silent touch unlock for all mobile and desktop browsers.

---

## ⚡ Zero-Lag Mobile Architecture

Optimized specifically for mid-range and modern mobile devices to guarantee **locked 60 FPS** without lag, freeze, or battery drain:

| Technique | Description |
| :--- | :--- |
| **Direct 32-Bit Pixel Buffering** | Renders thousands of pointillism particles directly into a single `Uint32Array` (`ImageData`) buffer, bypassing slow canvas 2D draw calls. |
| **$O(N)$ Bucket Depth Sorting** | Replaces $O(N \log N)$ sorting with a 512-bucket linked-list depth sorter, eliminating CPU stalls and garbage collection. |
| **CSS Hardware Glow** | Uses GPU-accelerated CSS `drop-shadow` instead of slow multi-pass canvas blur readbacks (`drawImage`), restoring full 60 FPS. |
| **Pre-Calculated PRNG Tables** | All particle coordinates, radial offsets, and colors are deterministic using Mulberry32 PRNG seed 11, pre-allocated in typed arrays. |
| **Viewport Locking** | Strict `100dvh`, `overflow: hidden`, `overscroll-behavior: none`, and `touch-action: none` prevents accidental browser pull-to-refresh or scrolling lag. |
| **Lifecycle Sleep** | Automatically pauses animation and audio when the browser tab is hidden or phone screen is turned off (`visibilitychange`). |

---

## 🗂️ Repository Structure

```text
Flowers-for-Aishaaa-coded-by-Krrish/
├── index.html                           # Zero-lag Pointillism Pink Lily web application
├── audio/
│   └── chalre-chalre-waal.mp3           # Acoustic background music (Chalre Chalre Waal)
├── python/
│   ├── lilyum.py                        # Original Pointillism Lily Python Pygame script
│   ├── lilyum_kod_gorselleri.pdf        # Visual botanical design & references
│   ├── errorythm_lily_neon_purple.py    # Python OpenCV/FFmpeg generator
│   └── requirements.txt                 # Python dependencies (numpy, pygame, opencv-python)
├── preview.png                          # Pointillism Lily render preview
├── vercel.json                          # Edge cache headers (no-cache for instant updates)
├── .vercelignore                        # Deployment configuration
├── .gitignore                           # Git ignores
└── README.md                            # Documentation & live links
```

---

## 🚀 Quick Start

### 1. View Live Website
Open [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app) in any mobile or desktop browser.
- **Tap Screen:** Unmutes / plays background audio instantly.
- **`Space` key:** Pause or resume bloom growth.
- **`R` key:** Reset bloom cycle.

### 2. Run the Python Pygame Version
```bash
git clone https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish.git
cd Flowers-for-Aishaaa-coded-by-Krrish
pip install -r python/requirements.txt
python python/lilyum.py
```

---

<div align="center">
Made with ❤️ by Krrish for Aisha
</div>
