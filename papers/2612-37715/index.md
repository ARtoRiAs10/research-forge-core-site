# Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing

- Paper: [2612.37715](https://arxiv.org/abs/2612.37715v1)
- Authors: Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present Camsistency, a training-free framework that adds no geometry estimation to the backbone, and instead uses the geometric correspondences implicit in its attention. Our key insight is that the attention of a frozen camera-controlled model already separates unobserved from observed content, and locates the corresponding content in a previously generated view. Building on this, a grounding gate detects the unobserved tokens of each new view, and cross-view attention routing aligns only their content with a previously generated view, keeping the observed regions faithful to the input video. Across three backbones from two model families, Camsistency increases the ratio of matched pixels between views in unobserved regions by up to 2.8x, outperforms methods that enforce consistency through explicit geometry, and improves the held-out PSNR of 4D reconstruction in these regions by up to 4.2 dB.

## Summary (pipeline, original wording)

_No summary generated._
