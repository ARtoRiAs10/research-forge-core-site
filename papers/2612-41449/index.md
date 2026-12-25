# RGBX-SR: RGB-Guided Intrinsic Super-Resolution

- Paper: [2612.41449](https://arxiv.org/abs/2612.41449v1)
- Authors: George Z. Wei, Michael Fischer, Krishna Kumar Singh, Jae Shin Yoon
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We address the problem of upsampling and restoring low-resolution intrinsic maps using high-resolution RGB images as guidance. A key challenge is that boundaries in RGB images do not necessarily correspond to those in intrinsic maps, as different intrinsic properties exhibit distinct geometric, material, and illumination discontinuities. This makes it difficult to selectively transfer high-frequency details from RGB images. To address this challenge, we propose RGBX-SR, a unified intrinsic super-resolution framework trained across multiple modalities to leverage shared scene information while accounting for their distinct relationships with RGB guidance. We further introduce multi-task boundary supervision to distinguish intrinsic-specific discontinuities and support structural reconstruction. Building on a pretrained flow-based image prior, we adopt two-stage training to first adapt the model to intrinsic reconstruction through conditional flow matching, then specialize it for deterministic, single-step refinement from low-resolution predictions, eliminating iterative sampling at inference. Experiments on high-resolution benchmarks demonstrate the effectiveness of our approach in recovering fine structures and refining intrinsic predictions. The project page is available at https://gzhihongwei.github.io/rgbx-sr/.

## Summary (pipeline, original wording)

_No summary generated._
