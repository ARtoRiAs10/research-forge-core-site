# Select, Don't Estimate: Cross-Modal Evidence for Correcting Misaligned LiDAR-Camera Fusion

- Paper: [2612.46834](https://arxiv.org/abs/2612.46834v1)
- Authors: Shencheng Zhou, Zhuoqun Zou, Quan Qian
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

LiDAR-camera fusion detectors rely on accurate scan poses and synchronized sensors. Pose errors may affect only some of the scans in a frame. Registration recovers the relative poses between scans, but it cannot tell which scans are correctly placed. Objects in the images can provide this information. We find that the reliability of this object-level evidence depends on how it is used. Used to estimate a 6-DoF pose, it shifts point clouds that were already correct, because detected boxes are noisy. Used to compare a few candidates from registration, it picks the correct group of scans in more than 92% of the multi-candidate frames at every spatial severity of MultiCorrupt. We present PickAlign, which corrects spatial and temporal misalignment under one principle: continuous corrections come from scan registration or ego motion, and cross-modal evidence serves only for discrete selection. In space, PickAlign selects one group of mutually consistent scans as the reference and corrects the remaining scans. In time, it jointly infers whether the LiDAR and each of the six cameras are late, compensates the late point cloud with ego poses, and masks late cameras. PickAlign requires no training and keeps the detector weights fixed. Under the most severe spatial misalignment, it restores the mAP of MV2DFusion and BEVFusion from 48.7 and 28.2 to 71.4 and 64.7, close to the 73.0 and 68.5 on clean data. Under the most severe temporal misalignment, the mAP rises from 35.5 and 30.0 to 52.8 and 46.9. Clean accuracy is preserved.

## Summary (pipeline, original wording)

_No summary generated._
