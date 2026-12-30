# MotionVIC: Privacy-Enhanced Video Individual Counting with Edge and Motion Vector Sensing

- Paper: [2612.46454](https://arxiv.org/abs/2612.46454v1)
- Authors: Shang-Fu Chen, Tsung-Han Lin, Wen-Huang Cheng, Kai-Lung Hua
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video Individual Counting (VIC) aims to count the total number of unique pedestrians appearing in a video. Existing VIC datasets, however, rely on photometric imagery that retains identifiable appearance. We introduce MVCrowd, to our knowledge the first appearance-free VIC dataset and benchmark, consisting only of sparse edge maps and 2D motion-vector (MV) fields. It contains 34.5K frames and 306K pedestrian annotations across 18 indoor and outdoor scenes. Benchmarking representative MOT and VIC methods on MVCrowd reveals a core challenge, which we term cross-frame association ambiguity: without photometric appearance, pedestrian correspondence becomes substantially more difficult. To address this challenge, we propose MotionVIC, a motion-driven VIC framework that explicitly exploits the retained MV field for cross-frame association. Motion-Guided Deformable Cross-Attention (MG-DCA) guides cross-frame feature sampling toward motion-projected locations. A Motion-Aware Descriptor Encoder (MADE) then encodes MV direction and magnitude into pedestrian descriptors, while Geometry-Aware Flow Reasoning (GAFR) incorporates motion-derived geometry into optimal-transport matching. Together, these components exploit motion at the feature, descriptor, and matching levels. MotionVIC outperforms all evaluated MOT and VIC methods across all three counting metrics, demonstrating that sensor-observed motion can support reliable VIC without photometric appearance. Project page: https://shangfuu.github.io/MotionVIC/

## Summary (pipeline, original wording)

_No summary generated._
