# FIRST: Faithful, Interactive, Realistic, Simulation-ready Twins

- Paper: [2612.51199](https://arxiv.org/abs/2612.51199v1)
- Authors: Gyeongrak Choe, Yeonsoo Park, Jeonghwa Heo, Jonguk Cheon, H. Jin Kim, Youngseok Jang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Interactive digital twins must remain faithful to the captured world, even under physics and object rearrangement. Yet existing methods alter the observed geometry and appearance, leave objects incomplete, or produce physically unstable scenes. We present FIRST, a framework that reconstructs faithful, photorealistic, and simulation-ready indoor digital twins from a single RGB video. Our key idea is to preserve observed surfaces while completing unseen regions consistently with their surroundings. We reconstruct instance-level meshes and Gaussian splats, and build a Structure Graph encoding physical relations between objects. Generative priors complete the unseen geometry, which we refine under observation, contact, and support constraints to obtain complete, physically stable objects. We then jointly fit mesh-anchored Gaussians to real images and geometry-grounded synthesized views, extending the observed appearance consistently to unseen surfaces. On ScanNet++ and Seasoned Place, FIRST outperforms state-of-the-art baselines in instance matching recall and rendering quality while preserving reconstruction fidelity after physics simulation. Object rearrangement tests on Seasoned Place further validate the geometry and appearance of newly revealed surfaces.

## Summary (pipeline, original wording)

_No summary generated._
