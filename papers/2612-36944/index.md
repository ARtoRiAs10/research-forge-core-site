# VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction

- Paper: [2612.36944](https://arxiv.org/abs/2612.36944v1)
- Authors: Heyue Qian, Jinhao You, Zhenze Wang, Zhuohang Lyu, Junwei Li
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Feed-forward 3D reconstruction models such as Visual Geometry Grounded Transformer (VGGT) jointly estimate camera poses and scene geometry from multiple images. However, scaling these models to long sequences is hindered by costly dense cross-frame attention, long-range geometric inconsistencies, and scale drift. Our analysis of VGGT reveals frame sinks: reference-frame Camera and Register tokens receive particularly high cross-frame attention per token, with substantial variation across attention heads. Motivated by these observations, we introduce VGGT-Confluence, a training-free framework that uses these reference tokens to guide selective cross-window communication. For each window at each global attention layer, our method selects complementary support windows and adaptively controls each head's access to remote reference and Patch tokens. We further construct a hierarchy of reference reconstructions from sparsely sampled frames to constrain relative window scales over progressively longer temporal spans. Across indoor and driving benchmarks, VGGT-Confluence achieves state-of-the-art results on key long-sequence tracking and reconstruction metrics, including an average ATE RMSE of 15.891 m on KITTI Odometry and an ATE of 0.131 m with a Chamfer distance of 0.373 m on 1,000-frame ScanNet-50. On the first 1,000 frames of three KITTI sequences, it reduces runtime by 21.6% relative to VGGT-Long and peak GPU memory by 66.2% relative to VGGT*. Code will be made publicly available.

## Summary (pipeline, original wording)

_No summary generated._
