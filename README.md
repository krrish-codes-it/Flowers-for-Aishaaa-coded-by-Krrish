<div align="center">

# 🌸 Flowers-for-Aishaaa-coded-by-Krrish

**Pointillism Pink Lily Animation — Python (`NumPy` + `Pygame`) & Zero-Lag Mobile Web Edition.**

[![Live on Vercel](https://img.shields.io/badge/Live%20Website-Vercel-ff5fa8?style=for-the-badge&logo=vercel&logoColor=white)](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
[![Python Pygame](https://img.shields.io/badge/Python-Pygame%20%2B%20NumPy-6ee787?style=for-the-badge&logo=python&logoColor=white)](python/lilyum.py)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Flowers--for--Aishaaa--coded--by--Krrish-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-krrish)

---

### 🔗 Live Deployment & Repository Links
- **Live Website (Vercel):** [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app)
- **Vercel Project:** [https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish](https://vercel.com/krrish21/flowers-for-aishaaa-coded-by-krrish)
- **GitHub Repository:** [https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-krrish](https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-krrish)

</div>

---

## ✨ Overview

**Flowers-for-Aishaaa-coded-by-Krrish** turns the generative **Pointillism Lily** Python artwork (`python/lilyum.py`) into an instant, mobile-smooth full-screen web experience alongside the original Python source code:
- Growing green pointillist stem & 4 swaying leaves emerging from a dusty lavender soil mound.
- 6 rotating, blooming 3D pink petals with yellow midribs, deep magenta spots, and additive glow.
- Emerging cream filaments with glowing orange anthers, rotating orbital halo rings, twinkling background stardust, and drifting golden/pink pollen sparkles.

---

## ⚡ Mobile Zero-Lag Engineering

- **O(N) 512-Bin Bucket Depth Sort:** Replaced `O(N log N)` JS comparator callbacks (`TypedArray.sort(fn)`) with a zero-allocation `512`-bin linked-list bucket sort (`< 0.3 ms` per frame).
- **32-bit `Uint32Array` Direct Pixel Stamping:** Uses `buf32.fill(BG_U32)` and direct 32-bit writes instead of per-byte RGB loops.
- **Adaptive Mobile Scaling:** Automatically scales canvas resolution (`450×800`, `S = 0.625`) and particle density (`0.72×`) on compact screens while preserving identical geometry, colors, and glow.
- **Zero-Waste Lifecycle:** Pauses `requestAnimationFrame` when the tab is hidden (`visibilitychange`), supports `prefers-reduced-motion`, and locks `100dvh` with zero scroll bounce.

---

## 🗂️ Repository Structure

```text
Flowers-for-Aishaaa-coded-by-Krrish/
├── index.html                  # Zero-lag HTML5 Canvas Pointillism Lily website
├── python/
│   ├── lilyum.py              # Original Python + NumPy + Pygame desktop script
│   └── requirements.txt       # Python desktop dependencies (numpy, pygame)
├── vercel.json                 # Edge caching headers
├── .gitignore                  # Excludes local virtualenvs & cache artifacts
└── README.md                   # Documentation, roadmap & live links
```

---

## 🗺️ Project Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Python Generative Art\n(lilyum.py NumPy + Pygame)"] --> P2["Phase 2: Web Canvas Port\n(Seeded PRNG + 3D Projection)"]
    P2 --> P3["Phase 3: Mobile Zero-Lag Repair\n(O(N) Bucket Sort + Uint32Array)"]
    P3 --> P4["Phase 4: GitHub & Vercel Live\n(Flowers-for-Aishaaa-coded-by-Krrish)"]
```

---

## 🚀 Quick Start

### 1. Run in Browser
Visit [https://flowers-for-aishaaa-coded-by-krrish.vercel.app](https://flowers-for-aishaaa-coded-by-krrish.vercel.app) or open [`index.html`](index.html).
- **`Space` / Pause button:** Pause or Resume animation
- **`R` / Restart button:** Replay bloom from `t = 0`

### 2. Run the Original Python Script
```bash
git clone https://github.com/krrish-codes-it/Flowers-for-Aishaaa-coded-by-Krrish.git
cd Flowers-for-Aishaaa-coded-by-Krrish

python3 -m venv .venv
source .venv/bin/activate
pip install -r python/requirements.txt
python python/lilyum.py
```

---

<div align="center">
  Coded by Krrish • Live at <a href="https://flowers-for-aishaaa-coded-by-krrish.vercel.app">flowers-for-aishaaa-coded-by-krrish.vercel.app</a>
</div>
