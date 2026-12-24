# Balanced Supervoxel Clustering for Large-Scale Urban Meshes

- Paper: [2612.39108](https://arxiv.org/abs/2612.39108v1)
- Authors: Qiaoyu Zhu, Guoqing Yang, Hui Huang
- Published: 2026-12-23 · Venue: IEEE Transactions on Visualization and Computer Graphics
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present a balanced supervoxel clustering framework for large-scale urban meshes. Our method operates directly on mesh faces and combines mesh-aware feature learning with differentiable region partitioning. Under a target region budget, the partitioning loop alternates geometry-aware soft face assignments with updates of feature, spatial, and normal region representatives, while face adjacency supports feature propagation and regularizes assignments during training. After hard assignment, a lightweight connectivity enforcement step removes most residual disconnected components. Experiments on SUM and Wuhan show balanced semantic alignment, boundary preservation, and geometric regularity, with the highest ASA, GR, and Boundary F1 across all target budgets in the reported face-based evaluation. EV is highest at all seven budgets on Wuhan and six of seven on SUM. In downstream tests, pooling predictions from a fixed face classifier within our supervoxels yields the highest mIoU and overall accuracy on both datasets.

## Summary (pipeline, original wording)

_No summary generated._
