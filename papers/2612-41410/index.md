# GeoPlan: Geometric Foundation Model as a Planner

- Paper: [2612.41410](https://arxiv.org/abs/2612.41410v1)
- Authors: Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict the corresponding camera poses, which form a planned trajectory after scale recovery and coordinate transformation. Architectural compatibility with the original GFM further enables privileged self-distillation from its reconstructions of future frames, improving planning and enabling pre-training on unposed in-the-wild driving videos. Experiments on both open-loop and closed-loop benchmarks demonstrate competitive planning performance, strong label efficiency, and favorable scaling with video pre-training data across trajectory-label budgets.

## Summary (pipeline, original wording)

_No summary generated._
