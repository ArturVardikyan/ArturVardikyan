### Artur Vardikyan — HTML5 Game Engineer

I build browser games with a focus on **game architecture, rendering performance, animation systems and developer
tooling**. My daily work is WebGL slot games that run on phones and desktops: the engine parts players never notice
when they work well, like reels that never flicker, assets that load fast and fit in GPU memory, and layouts that
scale from a phone in portrait to a wide desktop screen.

### Featured projects

| Project | What it shows |
|---|---|
| **[Reel Architecture Playground](https://github.com/ArturVardikyan/New-Reel-Architect)** · [live demo](https://arturvardikyan.github.io/New-Reel-Architect/) | A slot reel engine you can take apart in the browser: block strips, a single-tween spin loop, MobX flag stores, an unmasked upper layer, stress tests and resource cleanup. TypeScript strict, PixiJS 8, GSAP, React; 112 tests and CI. |
| **[KTX2 Converter](https://github.com/ArturVardikyan/KTX2Converter)** · [live demo](https://arturvardikyan.github.io/KTX2Converter/) | A Unity desktop tool that converts Spine and TexturePacker atlases from PNG to KTX2 (Basis Universal), plus a custom KTX2 loader for PixiJS v7. On the open demo atlases: −32% download size (measured) and −75% GPU memory (calculated for BC7 / ASTC). 59 Unity tests. |
| **[Spine Scene Viewer](https://github.com/ArturVardikyan/spine-scene-viewer)** · [live demo](https://arturvardikyan.github.io/spine-scene-viewer/) | A browser tool for viewing Spine files, building a scene from them by drag and drop, including nested slots, and checking files for mistakes. PixiJS 7, pixi-spine, KTX2, React, MobX; 45 tests and CI. Using it requires a Spine Editor license. |
| **[Betting Part Components](https://github.com/ArturVardikyan/betting-part-components)** · [live demo](https://arturvardikyan.github.io/betting-part-components/) | A bet validation engine with 12 configurable rules, integer money and autoplay loss limits, plus a React panel. The engine has no dependencies; 102 tests and CI. |

### Commercial experience

- HTML5 slot games in production: shared game core, reels, betting UI, Spine 4.1 animations, responsive layout
  from Figma designs (anchored containers, scaling and cropping from a 540×960 base).
- Asset pipeline and loading: KTX2 textures, lazy loading, memory and resource lifetime fixes.
- Unity / C#: desktop tools and casual games.

### Stack

**Main:** TypeScript, JavaScript, PixiJS 7/8, React, GSAP, MobX, WebGL, Spine<br>
**Also:** Unity, C#, Vite, Vitest, Figma

### What I care about

- **Architecture that survives a real project:** clear Store / View / Controller boundaries, components configured from data.
- **Measured, not guessed:** frame-by-frame tests, leak checks, GPU memory numbers before and after.
- **Engine-level details:** texture lifetimes, `Text` canvas cleanup, renderer lifecycle, seamless animation loops.

### Contact

[LinkedIn](https://www.linkedin.com/in/artur-vardikyan-930a2a293)
