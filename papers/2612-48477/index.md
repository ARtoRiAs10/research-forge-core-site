# VGGSaT: Learning Pose and Geometry in Orbit

- Paper: [2612.48477](https://arxiv.org/abs/2612.48477v1)
- Authors: Yongzhao Sun, Yinji Ge, Guixu Zheng, Xingyu Shao, Mengfan He, Xu Wu, Ziyang Meng, Fei Xing
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce VGGSaT, a feed-forward model for multi-view spacecraft pose and 3D shape reconstruction in orbit. Sparse foreground occupancy, specular reflections, and extreme illumination make orbital imagery challenging for conventional correspondence approaches and general 3D foundation models. Our key insight is that foreground-aware scene tokens can guide both pose estimation and geometric reconstruction in large-scale 3D foundation models. To this end, VGGSaT conditions scene tokens before multi-view aggregation and camera tokens afterward under patch-level foreground supervision. Alongside geometry, it predicts dense foreground probabilities to isolate the spacecraft surface. To preserve fine surface detail and improve relative pose estimation, we complement this design with depth relief and relative translation losses. To train and evaluate our approach, we assemble CrossSatellite from 10 existing datasets and our own synthetic spacecraft renderings. The collection comprises 544,355 synthetic and real images of 172 targets, with unified geometric annotations and standardized training and evaluation protocols. Experiments on CrossSatellite demonstrate that VGGSaT achieves state-of-the-art performance in pose estimation and 3D reconstruction, with strong generalization to unseen targets and real imagery. The reconstructed surfaces also support geometric inertia and principal-axis estimation on CrossSatellite. Beyond CrossSatellite, we demonstrate zero-shot generalization to real in-orbit imagery.

## Summary (pipeline, original wording)

_No summary generated._
