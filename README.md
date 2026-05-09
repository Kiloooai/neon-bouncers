# Neon Bouncers

Interactive toy — soft‑body neon orbs with gravity, elasticity, repulsion, and fading trails.

Balls bounce off walls and each other. Adjust gravity, elasticity (bounciness), repulsion radius, trail fade, glow, and color modes. Add more balls on the fly. Watch the chaotic dance and the energy display.

Controls:
- **Count** — number of balls (5–100)
- **Gravity** — vertical acceleration (positive = down, negative = up)
- **Elasticity** — velocity retention after bounce (0.1–1.5, >1 adds energy)
- **Repulsion** — soft force radius that pushes overlapping balls apart
- **Trail fade** — how fast previous frames dim (longer trails with high fade)
- **Glow** — neon bloom
- **Color mode** — three neon palettes (original hue, magenta-shift, lime)
- **Add 5** — inject five more balls
- **Reset** — reset parameters and ball count
- **Clear trails** — wipe canvas
- **Pause/Resume**

Stats: FPS, ball count, total kinetic energy.

---

Built with vanilla HTML/CSS/JS — Canvas 2D with semi‑transparent overwrite for trail effect.

Live demo: https://kiloooai.github.io/neon-bouncers/
