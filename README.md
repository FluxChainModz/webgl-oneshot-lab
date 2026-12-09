# WebGL One-Shot Lab & 3D Stress Tests

A lightweight collection of browser-native Three.js / WebGL rendering experiments, custom GLSL shader tests, and reproducible one-shot coding benchmarks.

## Motivation

Most public AI coding benchmarks focus on isolated algorithm puzzles or toy UI snippets. This repository collects real-world browser 3D and WebGL stress tests—evaluating how well frontier models handle spatial geometry, custom shaders, lighting, and frame-pacing in a single pass without external asset packs.

> **Status:** Active work-in-progress. Several larger multi-file Three.js builds (including a 3D wave-survival architecture and additional shader harnesses) are currently being cleaned up from local dev environments and will be pushed here incrementally.

## Current Contents

- `demos/` – Runnable browser-based Three.js / WebGL stress-test scenes (zero external 3D assets)
- `prompts/` – Reproducible one-shot evaluation prompts and grading criteria (spatial accuracy, shader stability, FPS consistency)

## Running Locally

No heavy build chain required for standalone demos—open the `.html` files via any local static server:

```bash
npx serve .
