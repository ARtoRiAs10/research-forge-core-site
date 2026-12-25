# WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input Fidelity

- Paper: [2612.41293](https://arxiv.org/abs/2612.41293v1)
- Authors: Man Jiang, Zhenshan Tan, Jialin Guan, Deyi Ji, Qi Zhu, Tianrun Chen, Lanyun Zhu, Xingyu Zhu, Xianyi Chen, Qi Cui, Cheng Chen, Yi Tan, Yanbin Hao
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Executable 3D worlds provide a controllable interface for video synthesis, with scene programs specifying geometry, motion, and camera trajectories. Translating these specifications into realistic videos requires preserving fine input structures and maintaining previously generated appearance across scene revisits. We present WorldGPT, a geometry-grounded video synthesis framework, together with a dataset suite for learning and evaluating both capabilities. The suite contains over 24K examples spanning text preservation, hand preservation, and appearance consistency. It combines rendered scenes with real hand videos, providing paired guidance and target videos, region annotations, aligned text-editing pairs, and paired trajectories through static and dynamic worlds. WorldGPT strengthens text and hand preservation through region-aware flow-matching supervision, emphasizing small but structurally important regions. For revisit consistency, geometry-addressed appearance memory uses known geometry and persistent surface correspondences to align historical appearance with target views. Validity filtering ensures reliable appearance reuse, without requiring geometry re-estimation from generated images. WorldGPT also supports local text and object editing through scene controls and appearance memory. Compared with the original Wan control model, WorldGPT improves hand keypoint PCK and text exact-match accuracy by 21.27 and 10.35 percentage points, respectively, and reduces cross-segment RGB mean absolute error by 64.9\% on static scenes and 62.0\% on dynamic scenes.

## Summary (pipeline, original wording)

_No summary generated._
