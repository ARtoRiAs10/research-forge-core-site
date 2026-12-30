# CharmHand: Camera-Space Hand Reconstruction via Anatomical Region Modeling

- Paper: [2612.46540](https://arxiv.org/abs/2612.46540v1)
- Authors: Xin Zhao, Pengzhan Zhou, Ziyi Li, Zhida Qin, Wentao Qu, Chao Chen, Jia-Wang Bian
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate camera-space hand mesh reconstruction from egocentric monocular RGB images is important for robot learning from human demonstrations. However, depth ambiguity and unreliable keypoint observations under occlusion hinder pose recovery. To address this, we propose CharmHand, a framework that treats anatomical hand regions as unified observations for precise camera-space pose estimation without explicitly relying on hand keypoints. A region-guided Transformer integrates regional responses, visibility, and kinematic relationships to recover wrist orientation and finger articulation from visible hand evidence. For camera-space alignment, we back-project regional boundaries into support planes to estimate wrist translation and refine rotation via variable projection. By learning a monotone risk derivative conditioned on geometric observations and the regressed wrist position, we further reduce translation correction to one-dimensional convex optimization along a geometrically constrained direction. Extensive experiments demonstrate that CharmHand achieves state-of-the-art accuracy among the evaluated single-frame reconstruction methods, highlighting the effectiveness of anatomical region modeling for this task. Code will be released soon.

## Summary (pipeline, original wording)

_No summary generated._
