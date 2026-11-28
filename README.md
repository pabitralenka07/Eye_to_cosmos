# Eye to Cosmos (ASCII Experience)

A procedural, zero-dependency ASCII art animation built with vanilla HTML5 Canvas and JavaScript.

The experience takes you on a cinematic journey starting from a blinking, gazing human eye that zooms in through the pupil into deep space, revealing a 3D starfield, shooting stars, a passing comet, and a pulsating, heart-shaped cosmic nebula.

## ✨ Features

- **Pure Vanilla Implementation**: No external libraries, fonts, canvas wrappers, or build tools required.
- **Procedural Graphics & Textures**:
  - Parametric eyelids with realistic curvature, crease shadows, and eyelashes.
  - Value noise & Fractal Brownian Motion (FBM) for skin textures, iris fibers, and organic nebula turbulence.
  - Implicit 3D algebraic curve for the heart nebula: $(x^2 + y^2 - 1)^3 - x^2 y^3 = 0$.
  - 3D parallax starfield with variable brightness, blinking frequencies, and lens flare crosses.
  - Dynamic celestial events (shooting stars and a long-tailed comet).
- **Photometric ASCII Rendering**:
  - 70-character density ramp mapping luminance to ASCII symbols.
  - Perceptual luminance weighting ($0.30R + 0.60G + 0.10B$).
  - Noise-based dithering to eliminate contour banding.
  - Responsive layout with automatic device pixel ratio (HiDPI / Retina) scaling.

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **`R`** | Restart the journey from the beginning |
| **`Space`** | Toggle Pause / Play |
| **`Esc`** | Pause animation |

## 🚀 Getting Started

Simply open `index.html` in any modern web browser or serve it with any local static server:

```bash
# Using Python
python3 -m http.server 8000

# Using Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000` in your browser.

## 📄 License

MIT
