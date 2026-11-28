# 👁️ Eye to Cosmos 🌌
### *A Procedural ASCII Demoscene Experience*

[![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=for-the-badge)](#-tech-stack--philosophy)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

```text
       .-''''-.
     .'  ____  '.
    /   / .--. \  \       ✦  *  .  ·   *  .  ·  ✦
   |   | ( 👁️ ) |   |  ───►    .   ✨   *  🌌  .
    \   \ '--' /  /      ✦  .  ·   *  ❤️  .  ·  ✦
     '.  '----'  .'
       '-....-'
```

---

## 🌟 Overview

**Eye to Cosmos** is a browser-native, procedural ASCII art animation that seamlessly merges human anatomy with the infinite expanse of the universe. 

Starting with an organic, gazing eye that blinks and exhibits natural micro-saccades, the camera dives exponentially through the pupil aperture into deep space. The gaze dissolves into a 3D parallax starfield, shooting stars, an interstellar comet, and a pulsating, heart-shaped cosmic nebula.

Built with **100% vanilla JavaScript and HTML5 Canvas** — zero external libraries, zero web fonts, zero images, zero build steps.

---

## 🎬 The Cinematic Journey

```
 0.0s ───────── 0.9s ───────── 4.0s ──────── 5.4s ──────── 6.9s ──────── 8.9s ──────── 34.9s+
   │              │              │            │            │            │             │
🌅 Fade In   👁️ Eye Opens   😌 Blink    🚀 Dive In   ✨ Stars     💖 Nebula     ☄️ Comet
  Ambient       Organic        Lifelike     Exponential  3D Parallax  Pulsating     Celestial
  Gaze          Lids & Iris    Action       Zoom Curve   Field        Heart Beat    Flyby
```

| Time | Phase | Description |
| :--- | :--- | :--- |
| **0.0s – 0.9s** | **🌅 Awakening** | Subtle ambient fade-in with dark vignetting and noise shading. |
| **0.9s – 4.0s** | **👁️ The Gaze** | Upper and lower eyelids open organically. Involuntary eye saccades, iris radial fibers, and a specular cornea catchlight come to life. |
| **4.0s – 4.36s** | **😌 Natural Blink** | Smooth cubic-eased eyelid closure and reopening. |
| **5.4s – 33.4s** | **🚀 Pupil Hyperspace** | An exponential zoom ($z = e^{\ln(14) \cdot \text{prog}}$) plunges through the pupil directly into deep space. |
| **6.9s+** | **✨ 3D Starfield** | 3,200 dynamic depth-sorted stars illuminate with variable twinkling frequencies, warm/cool color temperatures, and lens-flare crosses. |
| **8.9s+** | **💖 Heart Nebula** | A cosmic nebula forms via algebraic cardioid equations, distorted by FBM turbulence and pulsing with a gentle heartbeat. |
| **30.0s+** | **🌠 Meteor Showers** | High-velocity shooting stars streak across the cosmic void. |
| **34.9s+** | **☄️ Interstellar Comet** | A slow-moving, long-tailed comet glides gracefully across the horizon. |

---

## 🧠 Procedural Generation & Math

This project renders every pixel, curve, and star entirely through algorithmic mathematics:

### 📐 1. Parametric Eyelids & Cornea Geometry
The eyelid contours, crease depth, and brow shadows are computed parametrically using continuous polynomial curves:
- Eyelid curvatures calculated via quadratic profile offsets.
- Eyelashes rendered dynamically with directional angle vectors matching eyelid curvature.
- Dynamic specular catchlight rendered via Gaussian falloff:
  $$I_{\text{catch}} = \exp\left(-\frac{(x - x_0)^2}{\sigma_x^2} - \frac{(y - y_0)^2}{\sigma_y^2}\right)$$

### 🌪️ 2. Value Noise & Fractal Brownian Motion (FBM)
Organic textures (skin pores, iris fibers, nebula smoke) avoid repetitive patterns using 3-octave FBM:
$$\text{FBM}(x, y) = 0.55 \cdot \text{Noise}(x, y) + 0.30 \cdot \text{Noise}(2.31x, 2.31y) + 0.15 \cdot \text{Noise}(5.17x, 5.17y)$$

### ❤️ 3. Implicit Algebraic Heart Nebula
The nebula’s outer silhouette morphs from a cosmic dust ring into a cardioid heart using the implicit algebraic surface formula:
$$(x^2 + y^2 - 1)^3 - x^2 y^3 = 0$$
Layered with dynamic FBM turbulence, the nebula breathes with a rhythmic heartbeat modulation.

### 🔠 4. Photometric ASCII Density & Dithering
Luminance is calculated using standard perceptual coefficients:
$$L = 0.30R + 0.60G + 0.10B$$
- Mapped onto a **70-character density ramp**:
  ```text
  " .'`^",:;Il!i><~+_-?][}{1)(|\/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$"
  ```
- **Spatial Dithering**: Micro-random noise dithering eliminates banding across smooth gradients.
- **Tone Mapping**: Exponential compression prevents color saturation clipping:
  $$C_{\text{final}} = (1 - e^{-2 C}) \cdot \text{Vignette} \cdot \text{Fade}$$

---

## 🎮 Interactive Controls

| Key | Symbol | Function |
| :---: | :---: | :--- |
| <kbd>R</kbd> | 🔄 | **Restart** — Re-seeds stars and replays the journey from the beginning |
| <kbd>Space</kbd> | ⏯️ | **Pause / Resume** — Seamless time freeze without desyncing animations |
| <kbd>Esc</kbd> | ⏸️ | **Pause** — Instantly freezes current animation frame |

---

## 🚀 Quick Start

No Node.js, npm, bundlers, or servers needed. Simply open the file!

### Method 1: Direct File Open
Double click [`index.html`](index.html) or open it directly in Google Chrome, Firefox, Safari, or Edge.

### Method 2: Local Static Server
If you prefer running via a local server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node (npx)
npx serve .

# Using PHP
php -S localhost:8000
```
Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## 📁 Repository Structure

```text
Eye_to_cosmos/
├── 📄 index.html      # Minimal canvas container & semantic layout
├── 🎨 style.css       # Full-viewport reset & responsive monospace styling
├── ⚡ script.js       # Core engine: math, timeline, procedural generation, render loop
├── 🛡️ .gitignore      # Ignores OS/editor temporary files
└── 📖 README.md       # Project documentation & visual guide
```

---

## ⚡ Tech Stack & Philosophy

- **100% Vanilla Web Technologies**: Zero runtime libraries (`Three.js`, `p5.js`, `lodash`, etc. are intentionally omitted).
- **High-DPI / Retina Ready**: Automatically adapts to `devicePixelRatio` with crisp monospace rendering.
- **Responsive Geometry**: Dynamically computes grid rows and columns on viewport resize for perfect aspect ratio preservation.
- **Ultra-Lightweight**: Entire codebase weighs less than **10 KB** uncompressed!

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). Feel free to fork, experiment, and build your own procedural ASCII worlds! 🚀✨

---

<p align="center">
  Made with ❤️ & math by <a href="https://github.com/pabitralenka07">Pabitra Lenka</a>
</p>
