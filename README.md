# Particle Universe 🌌

A living galaxy in your browser — thousands of glowing particles seeded into
spiral arms with differential rotation and a self-healing physics model.
Disturb it and it gracefully reforms. Single self-contained HTML file, no
build step, no dependencies, runs fully offline.

**▶ Live:** https://sean-kim05.github.io/particle-universe/

## Controls

| Input | Effect |
| --- | --- |
| **Move** the mouse | Particles orbit and swirl around the cursor in a vortex |
| **Click / tap** | Supernova burst — an explosive shockwave that scatters particles |
| **Space** | Galactic pulse — the whole galaxy implodes inward, then blooms back out |
| **B** / hold **Shift** | Black-hole mode — a strong inward pull at the cursor |
| **H** | Hide / show the on-screen hints |

## How it works

- **Two layered canvases** — a static background (nebula gradient + procedural
  starfield + vignette) and a transparent foreground for the particles.
- **Trails** are produced by *erasing* foreground alpha each frame
  (`destination-out`) so the starfield shows through, while particles are drawn
  additively (`lighter`) for a real glow.
- **Self-healing galaxy** — each particle is softly spring-pulled toward a
  slowly rotating "home" position, so any disturbance (vortex, burst, pulse)
  naturally relaxes back into the spiral.
- **Pre-rendered glow sprites** (one per hue) keep thousands of particles
  rendering smoothly at 60fps.

Built in a single file — open `index.html` and enjoy.
