# WebGL One-Shot Lab

A lightweight collection of browser-native Three.js / WebGL rendering experiments, procedural shader stress tests, and reproducible one-shot coding benchmarks.

## Motivation

Most public AI coding evaluations focus on isolated algorithm puzzles or toy UI components. This repository focuses on real-world browser 3D and WebGL stress tests—evaluating how well models handle procedural geometry, custom GLSL shaders, dynamic lighting, and frame pacing in a single pass without external 3D asset packs.

> **Status:** Active work-in-progress. Larger multi-file Three.js / Vite projects (including a 3D wave-survival FPS architecture and additional shader harnesses) are currently being cleaned up from local development environments and will be pushed here incrementally.

## Current Contents

- `Grand_Prismatic_Orrery.html` – Procedural Three.js / WebGL orbital and prismatic shader stress test (zero external 3D assets)
- `Koi_Pond_Demo.html` – Browser-native WebGL water, lighting, and procedural motion demo testing visual fidelity and frame pacing

## Evaluation Criteria

Each standalone scene is designed to test practical browser graphics constraints:
- **Zero-asset execution:** Fully self-contained procedural geometry and materials in a single file
- **Spatial & mathematical accuracy:** Stable orbital paths, proportions, and camera controls
- **Shader & lighting quality:** Clean GLSL implementation without visual artifacts or WebGL console errors
- **Runtime stability:** Smooth frame pacing in standard WebGL2-capable browsers

## Running Locally

No build step is required for the standalone demos. Clone the repository and start any local static server from the project root:

```bash
git clone [https://github.com/FluxChainModz/webgl-oneshot-lab.git](https://github.com/FluxChainModz/webgl-oneshot-lab.git)
cd webgl-oneshot-lab
npx serve .
```

Or with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a WebGL2-capable browser and select either `.html` demo.

## Roadmap

- [ ] Add a standardized FPS / frame-time overlay across all test scenes
- [ ] Add a `prompts/` folder with reproducible one-shot prompts and scoring rubrics
- [ ] Publish multi-file Three.js / Vite 3D architecture modules
- [ ] Document cross-model one-shot evaluation logs and failure modes

## License

MIT — see [LICENSE](./LICENSE) for details.
