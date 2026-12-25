# EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries for Collaborative Video Diffusion

- Paper: [2612.41193](https://arxiv.org/abs/2612.41193v1)
- Authors: Hengyi Zhang, Jiayu Chen, Minyu Li, Maoliang Li, Yongyan Liu, Zihao Zheng, Guojie Luo, Xiang Chen
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion Transformers (DiTs) achieve strong video generation quality but incur substantial inference costs due to repeated processing of dense spatiotemporal tokens. Existing large--small model collaboration methods reduce this cost by assigning different denoising stages to models of different capacities, while still treating the entire video uniformly at each step. We observe that the capability difference between large and small DiTs is highly non-uniform not only along the denoising trajectory, but also across temporal segments and spatial regions. Based on this observation, we propose EcoVideo++, a training-free hierarchical capacity orchestration framework that progressively allocates large-model computation at step, temporal, and spatial levels. The small model provides global predictions, while the large model selectively refines difficult regions with preserved spatiotemporal context and smooth prediction fusion. On Wan2.1, Wan2.2, and CogVideoX, EcoVideo++ achieves 2.29--2.93$\times$ end-to-end speedups over large-only inference, with VBench scores 0.0015--0.0027 lower.

## Summary (pipeline, original wording)

_No summary generated._
