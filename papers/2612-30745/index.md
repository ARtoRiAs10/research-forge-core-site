# SAGE: A Few-Shot Adaptive Model for Semantic-Geometric Scene Understanding

- Paper: [2612.30745](https://arxiv.org/abs/2612.30745v1)
- Authors: Arda Eren Dogru, Gabriele Rosi, Fabio Cermelli, Carlo Masone
- Published: 2026-12-18 · Venue: IEEE Robotics and Automation Letters
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Autonomous robots require real-time, multi-task scene understanding from raw sensor data, yet existing models demand large annotated datasets and full retraining whenever the deployment environment changes. We introduce a new few-shot multi-task scene understanding setting in which a single model is adapted to a new environment from a handful of annotated images, and propose SAGE, a few-shot adaptive model designed for this setting. SAGE jointly predicts semantic segmentation, depth, and surface normals from a single RGB image through a shared query-based architecture with task-specific decoding heads and the segmentation head classifying queries against CLIP text embeddings of the target classes. The model is first pre-trained on Hypersim, a large-scale photorealistic synthetic dataset, to acquire a general semantic-geometric representation, and then adapted to a target environment efficiently via LoRA, updating only a small subset of weights while preserving the jointly learned representations. Experiments on NYU Depth v2, Cityscapes, DIODE, KITTI and VKITTI2 show that SAGE adapts across all three tasks with as few as 24 annotated images, matching or surpassing state-of-the-art methods trained with substantially more data.

## Summary (pipeline, original wording)

_No summary generated._
