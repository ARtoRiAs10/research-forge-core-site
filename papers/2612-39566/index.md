# EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS

- Paper: [2612.39566](https://arxiv.org/abs/2612.39566v1)
- Authors: Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration. Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new cone-beam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer, and a physically-plausible detector model for real scanners. Lagrangian-CT improves on the state of the art on synthetic sparse-view scans in about two minutes per volume. On real scans, it outperforms NeAT by more than 1 dB with sparse views at a quarter of its training time and matches it with limited angles.

## Summary (pipeline, original wording)

_No summary generated._
