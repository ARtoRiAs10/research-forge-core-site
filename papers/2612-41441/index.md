# Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

- Paper: [2612.41441](https://arxiv.org/abs/2612.41441v1)
- Authors: Wei Cao, Hao Zhang, Jiapeng Tang, Yuxuan Xue, Yulun Wu, Yingying Li, Ning Yu, Yaoyao Liu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap, multi-camera capture covers only recorded views, and most internet videos come from a single camera. As a result, evaluations on real videos rely on realism or semantic metrics, which do not measure camera following or subject preservation. To tackle this, we introduce RetakeBench, an object-centric benchmark for evaluating camera redirection of real dynamic videos under extreme viewpoint changes. Its training-free pipeline builds pseudo-4D ground truth by reconstructing each source video as a 4D scene and completing the moving subject, so the same dynamics can be retaken along multiple trajectories. Based on this ground truth, we measure camera accuracy and propose object fidelity. On 83 cases and seven models, CLIP, FID/FVD, and VBench often reward videos that miss the trajectory or break the subject, whereas our metrics agree with human judgment.

## Summary (pipeline, original wording)

_No summary generated._
