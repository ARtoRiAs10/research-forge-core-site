# RayCode: Thinking with Rays for Zero-Shot Spatial Reasoning

- Paper: [2612.37097](https://arxiv.org/abs/2612.37097v1)
- Authors: Zhengyi Lu, Aswini Sivakumar, Yao Qiang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multimodal large language models still struggle with spatial reasoning from video, most of all with direction. Existing video-based models typically reprocess frames for each query. Models that read world-frame scene descriptions must transform coordinates into the query's reference frame themselves, often confusing left and right. We propose RayCode, a training-free agent that leverages the representation passed from perception to reasoning. Perception builds a Ray World once per scene, encoding each detected object as a ray in the coordinate frame of its own viewpoint. For each query, a general-purpose LLM reads a compact ray record and calls calibrated ray tools to compute directions, distances, sizes, and spatial ordering in the query's reference frame, without accessing images or world coordinates. Compared with the same model processing video frames directly, RayCode gains 5.5 points on VSI-Bench and 10.0 points on STI-Bench while using fewer than half as many input tokens, with a particularly notable gain of 29.1 points on relative-direction tasks.

## Summary (pipeline, original wording)

_No summary generated._
