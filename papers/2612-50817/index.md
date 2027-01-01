# PHAME: Polar Hierarchical Adaptive Multi-task Encoder for Joint 3D Detection and Occupancy Prediction

- Paper: [2612.50817](https://arxiv.org/abs/2612.50817v1)
- Authors: Yong Du, Jiacheng Gu, Ying Wang, Ming Lin
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Bird's-eye view (BEV) representation has become the dominant paradigm for multimodal autonomous driving perception, enabling cross-sensor alignment and dense shared feature learning. However, depth estimation errors, calibration biases, and ego-motion distortions cause cross-modal BEV misalignment and degrade fusion performance. To address this geometric misalignment, we propose PHAME, a three-stage pipeline. At the pre-fusion stage, estimated visual depth is adaptively fused with sparse LiDAR priors, and vision-LiDAR temporal receptive windows are aligned to alleviate geometric inconsistency. At the fusion stage, a multi-scale hierarchical multimodal fusion module with polar adaptive Gaussian-weighted sampling mitigates cross-modal misalignment. At the task stage, PHAME supports joint 3D detection and occupancy (OCC) prediction: inter-task feature disentanglement stabilizes joint optimization, and a multi-scale cross-attention two-stage detector boosts recall via motion-compensated historical proposals. Evaluations on nuScenes show that PHAME outperforms recent single- and multi-task baselines on both tasks under comparable or weaker settings. With a stronger LiDAR backbone, PHAME delivers state-of-the-art-level performance on both tasks with lower BEV grid resolution. Furthermore, it holds engineering potential for pruning into a lightweight fully-convolutional variant, with anticipated negligible performance drop and promising cross-hardware adaptability for onboard deployment.

## Summary (pipeline, original wording)

_No summary generated._
