# AstroOrbit 3D

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=flat-square)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=flat-square)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black&style=flat-square)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-0f766e?style=flat-square)](https://enesbinmalik.github.io/AstroOrbit-3D/)

> **Zero-dependency orbital station capture game** built with vanilla HTML5 Canvas, CSS3, and ES6+ JavaScript. No external libraries, no build step, playable instantly on GitHub Pages.

## Live Demo

**https://enesbinmalik.github.io/AstroOrbit-3D/**

> Open in GitHub Pages → https://enesbinmalik.github.io/AstroOrbit-3D/

The demo loads the single `index.html` from the `main` branch. First interaction unlocks audio.

## Project Summary

**AstroOrbit 3D** is a browser-based orbital mechanics game rendered entirely on an HTML5 `<canvas>`. The world is simulated with Newtonian gravity and a fixed-step numerical integrator (RK4), which yields stable, frame-rate independent orbits. While flying, the game draws the future path under gravity as a dashed neon polyline (trajectory prediction).

### Physics

- Newton's universal gravitation law: $F = G \cdot \frac{m_1 \cdot m_2}{r^2}$.
- For test particles the two-body force reduces to $F = \mu \cdot \frac{m}{r^2}$.
- Numerical integration uses classic RK4 with a fixed timestep, giving deterministic, frame-rate independent motion.
- Docking is allowed only when the shuttle speed is below 15 m/s.

### Visuals

- Multi-layer star field with parallax.
- Perspective space horizon.
- Atmospheric glow and shaded 3D planets.
- Plasma thruster particles for the shuttle.
- Web Audio API synthesized sound effects (thrusters, impacts, docking) with a mute toggle.

## Missions (1–8)

| # | Mission | Objective |
|---|---|---|
| 1 | Alçak Yörünge Kalibrasyonu | Use the gravity well of a single terrestrial planet to draw the correct orbit to the station. Brake with Space and dock below 15 m/s. |
| 2 | Ay Sapanı | Slip through the gravity corridor between the orbiting satellite and the main planet, saving fuel by threading the shadow of the moon. |
| 3 | Halkalı Dev Geçişi | Sail along the outer orbit of a ringed gas giant and reach the station. Track the predicted trajectory line continuously. |
| 4 | Asteroit Koridoru | Thread the dense asteroid swarm or use the planet's near orbit to slip past the asteroid corridor. |
| 5 | İkili Yıldız Rezonansı | Cross the resonance point between two binary stars and complete the high-energy transfer. |
| 6 | Kızıl Kanyon Yaklaşması | Turn the gravity of a crimson planet to your advantage and make a soft landing at the station. |
| 7 | Üçlü Kütleçekim Otoyolu | Read the complex gravity gradients between a star, an ice world and a moon, and use fuel efficiently. |
| 8 | Derin Uzay Sınavı | Cross the star, the ringed ice world and the fragmented asteroid swarm, then dock with a limited fuel reserve. |

## Gameplay & Controls

| Action | Key / Control |
|---|---|
| Thrust forward | `W` / `↑` / swipe up |
| Backward | `S` / `↓` / swipe down |
| Strafe left | `A` / `←` / swipe left |
| Strafe right | `D` / `→` / swipe right |
| Quick restart (current mission) | `R` |
| Mute / Unmute | `M` or the sound button (top-right) |

Dock with the station only when the shuttle speed is below 15 m/s. Mission progress is saved in `localStorage`.

## Installation & Local Running

No build toolchain required. Follow these steps to run locally:

1. **Clone the repo** (or download the `.zip`):
   ```bash
   git clone https://github.com/EnesBinMalik/AstroOrbit-3D.git
   cd AstroOrbit-3D
   ```

2. **Open `index.html`** in a Chromium-based browser (Chrome, Edge, Brave, Firefox). The canvas auto-resizes to the window and scales with `devicePixelRatio`.

## Developer Signature

<div align="center">

**Developed &amp; Engineered by Enes Öztürk**

</div>

---

**Issues / Feedback?** Open an issue on GitHub or contact via the portfolio link.
