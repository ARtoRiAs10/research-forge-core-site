# DTD-Amodal: Structure-and-Detail Dual-Teacher Distillation for Fast and High-Quality Amodal Completion

- Paper: [2612.34863](https://arxiv.org/abs/2612.34863v1)
- Authors: Chengjie Yi, Xinyang Li, Zhangyu Lai, Shengchuan Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Amodal completion aims to reconstruct plausible content for occluded regions. Although diffusion models exhibit strong generative ability, their application to amodal completion is limited by scarce ground-truth occlusion data and expensive iterative sampling. We propose DTD-Amodal, a novel Structure-and-Detail Dual-Teacher Distillation framework for fast and high-quality amodal completion. A structure-aware teacher provides structural completion guidance, while a detail-rich generative teacher enhances visual realism. Notably, the student distillation stage requires no paired amodal annotations and can leverage large-scale unlabeled web images. To coordinate the two teachers, we introduce Noise-Adaptive Teacher Routing, which routes supervision according to the diffusion noise level: the Structure Teacher guides high-noise stages for structural reasoning, while the Detail Teacher refines low-noise stages for texture fidelity. This design enables efficient 4-step inference while preserving structural consistency and photorealism. Extensive experiments show that our method improves structural accuracy and visual quality over strong baselines, generalizes qualitatively to unseen scenes, and supports flexible text-guided control.

## Summary (pipeline, original wording)

_No summary generated._
