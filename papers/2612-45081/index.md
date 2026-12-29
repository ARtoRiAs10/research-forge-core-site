# ST-JEPA: JEPA-Enhanced Temporal Scene-Trajectory Representation Learning for End-to-End Autonomous Driving

- Paper: [2612.45081](https://arxiv.org/abs/2612.45081v1)
- Authors: Cheng Chi, Yun Wang, Kaixin Xiong, Jiayi Guan, Zhenxin Zhu, Guang Chen, Hangjun Ye, Xin Yang, Bing Wang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

End-to-end autonomous driving requires compact representations that preserve planning-relevant spatial and temporal context. Recent ViT-based E2E planners often introduce trajectory queries only after visual feature extraction, which limits the interaction between planning intent and visual representation learning during encoding. In compact-token variants, scene tokens typically receive auxiliary supervision without direct self-supervision on their latent representations. To address these limitations, we present ST-JEPA, a temporal scene-trajectory representation learning framework with two key designs: scene-trajectory encoding and JEPA-enhanced representation learning. First, ST-JEPA injects camera-aware scene tokens and ego-conditioned trajectory tokens directly into the visual encoder, enabling them to interact with image patches throughout feature extraction. Interleaved temporal global-register attention further aggregates cross-frame context and propagates the updated representations through subsequent backbone blocks. Second, ST-JEPA uses two complementary mechanisms for joint-embedding predictive learning. An online scene-trajectory JEPA objective predicts compact scene and trajectory representations from masked observations, using targets produced by an EMA teacher from unmasked inputs. This training-only objective provides latent self-supervision directly at the compact planning bottleneck. In parallel, we adapt JEPA pretraining to driving videos, project the resulting spatiotemporal latent features into the token space, and fuse them with the native scene representation in the planner's memory. ST-JEPA achieves state-of-the-art performance on NAVSIM-v1, NAVSIM-v2, and the closed-loop HUGSIM benchmark, with systematic ablations validating the benefits of scene-trajectory encoding, temporal interaction, and JEPA-based representation learning. We will release the code.

## Summary (pipeline, original wording)

_No summary generated._
