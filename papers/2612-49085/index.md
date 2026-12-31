# A Unified 3D Generation Model for the Agent Era

- Paper: [2612.49085](https://arxiv.org/abs/2612.49085v1)
- Authors: Jianfeng Xiang, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong, Jiaolong Yang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In the agent era, 3D creation is increasingly shifting from single-pass synthesis toward closed-loop workflows that flexibly compose generation, inspection, and modification. Existing 3D generative systems, however, typically rely on specialized models trained for individual stages of a predefined workflow. We introduce TRELLIS.3, a unified 3D generative foundation model that decouples model training from workflow design. We formulate diverse 3D operations as conditional geometry generation within a designated spatial domain, guided by semantic references, 3D spatial cues, and clean geometric context. By varying the domain, resolution, and conditions, an agent can use the same model to generate coarse shapes, refine surface details, complete missing regions, edit local geometry, extend scenes, or synthesize individual parts from references. To realize this formulation, we develop a VAE-free, local-global 3D Diffusion Transformer that performs flow matching directly on an explicit surface-displacement field, supporting open and non-manifold topologies while preserving untouched regions without re-encoding drift. Despite being designed to support a wide range of 3D operations, TRELLIS.3 achieves state-of-the-art image-to-3D generation quality. Beyond standalone generation, agents can compose its capabilities at inference time, independently or in collaboration with human creators, to enable diverse workflows, including ultra-high-resolution asset generation, large-scale scene generation, reference-guided part decomposition, multi-turn editing, and generative 3D reconstruction. By unifying diverse geometric operations within a single model, TRELLIS.3 opens new possibilities for flexible, agent-driven 3D content creation.

## Summary (pipeline, original wording)

_No summary generated._
