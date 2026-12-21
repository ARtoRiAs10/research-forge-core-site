# PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments

- Paper: [2612.30678](https://arxiv.org/abs/2612.30678v1)
- Authors: Maxime Mérizette, Nicolas Audebert, Pierre Kervella, Jérôme Verdun
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Semantic and instance segmentation of 3D point clouds is fundamental to applications such as autonomous driving, robotics, and Building Information Modeling (BIM). Indoor point clouds in particular remain challenging due to their high density of small objects. Benefiting from deep learning in these scenarios requires alleviating the cost of point cloud acquisition and labeling at a large scale. We present PICS (Procedural Indoor Point Cloud Synthesis), a dataset entirely generated and labeled without any human input, focusing on challenging indoor residential environments. PICS achieves a high-level of diversity thanks to procedural generation, allowing us to generate a virtually infinite number of 3D scenes without human action. We then produce realistic 3D point clouds using physics-based simulation based on virtual TLS sensors, to reproduce the high-density clouds, artifacts and occlusions found in real scans. PICS covers more than 65 billion points over 100,000m$^2$, labeled across 80 semantic classes, thus making it the largest indoor synthetic point clouds dataset for instance and semantic segmentation. We show that PICS can serve as a pretraining dataset for semantic segmentation of 3D indoor point clouds benchmarks, such as S3DIS, INLUT3D and 3DSES. Our experiments demonstrate that pretraining on PICS achieves on par or better performance compared to models pretrained on real datasets (e.g., ScanNet), improving mIoU by +3.6% on average across INLUT3D and 3DSES. Additionally, we show that PICS surpasses training from scratch by +14.3% on average, cutting down on training times. We release PICS, both the labeled point clouds and the original 3D scenes, at https://merizetm.github.io/PICS/.

## Summary (pipeline, original wording)

_No summary generated._
