### Hi, I'm Artur 👋

Senior frontend developer working on **WebGL slot games** for the browser and mobile web.
I build the parts players never notice when they work well: reels that never flicker, assets that load fast
and fit in GPU memory, and UI that scales from a phone in portrait to a wide desktop screen.

**Stack I use every day:** TypeScript / JavaScript · React 18 · PixiJS (v7 and v8) · `@pixi/react` · GSAP ·
MobX · Spine 4.1 · KTX2 / Basis Universal textures · Vite · Vitest · Figma-driven responsive layout

### Featured projects

| Project | What it shows |
|---|---|
| **[Reel Architecture Playground](https://github.com/ArturVardikyan/New-Reel-Architect)** · [live demo](https://arturvardikyan.github.io/New-Reel-Architect/) | A slot reel engine you can take apart: block strips, a single-tween loop, MobX flag stores and reactions, an unmasked upper layer, small-reel boards. TypeScript strict, PixiJS 8, 112 tests (frame-by-frame headless engine tests + UI tests), CI. |
| **[KTX2Converter](https://github.com/ArturVardikyan/KTX2Converter)** | A desktop tool that turns PNG art into KTX2 (Basis Universal) textures, with a PixiJS v7 runtime demo and benchmarks of file size and GPU memory against PNG. |

### What I care about

- **Architecture that survives a real project:** clear Store / View / Controller boundaries, every component configurable from data.
- **Measured, not guessed:** leak checks, frame-by-frame tests, GPU memory numbers before and after.
- **Engine-level details:** texture lifetimes, `Text` canvas cleanup, single-renderer lifecycle, seamless animation loops.
