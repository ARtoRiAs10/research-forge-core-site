# Normal-Guided Seeding and Selective Gaussian Mapping for Training-Free Open-Vocabulary 3D Occupancy Prediction

- Paper: [2612.44764](https://arxiv.org/abs/2612.44764v1)
- Authors: Shizhang Fanga, Jianming Weia, Qi Zheng
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training-free open-vocabulary 3D occupancy prediction enables robots to map unfamiliar indoor spaces and locate objects by name without collecting training data for each new environment. Learned occupancy predictors can struggle to generalize when room layouts, viewpoints or sensors differ from those in the training data. Fitting Gaussians directly to an RGB-D sequence reduces this dependence on training data, but the resulting map can miss object interiors and falsely mark narrow gaps as occupied where Gaussian responses overlap. To address these issues, we propose NS-Occ, a training-free framework for open-vocabulary 3D occupancy prediction. In this framework, Normal-Guided Interior Seeding (NIS) pairs each eligible surface Gaussian with an interior Gaussian along the local inward normal. This placement extends coverage into the object without shifting the sample along the estimated surface. To suppress spurious occupancy caused by Gaussian responses from adjacent objects, we propose Selective Gaussian Occupancy Mapping (SGOM), which requires stronger geometric support when class evidence is diffuse. It assigns labels to retained voxels separately by opacity-weighted voting. During online mapping, SGOM reuses optimized parameters across overlapping windows and limits updates to new, revised or nearby keyframes to reduce redundant computation. Compared with existing state-of-the-art results, NS-Occ improves IoU and mIoU by 2.09 and 0.99 percentage points on ReplicaOcc and by 1.86 and 1.07 points on EmbodiedOcc-ScanNet, respectively. Across 137 ScanNet sequences, selective updates reduce the mean time spent updating Gaussians per scene by 59.4\% relative to full-window optimization while maintaining prediction accuracy. We have released the source code at \textcolor{blue}{https://github.com/encounter7777/NS-Occ}.

## Summary (pipeline, original wording)

_No summary generated._
