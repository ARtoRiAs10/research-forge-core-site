# S$^2$-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models

- Paper: [2612.48468](https://arxiv.org/abs/2612.48468v1)
- Authors: Zeqiang Zhang, Zhao Yang, Julian Zeitler, Fabian Wurzberger, Maximilian Otte, Xinrui Zu, Jacob Eeuwe Kooi, Lincen Yang, Shujian Yu, Daniel Alexander Braun
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Joint-embedding predictive architectures (JEPAs) enable effective model-predictive control in latent space without decoders, rewards, or pixel reconstruction. However, standard single-vector embeddings compress visual scenes into monolithic representations, exposing no internal spatial structure or object-level correspondence. Existing structured alternatives address this limitation by relying on pixel decoders, explicit temporal trackers, or heavy pretrained foundation models. In this work, we demonstrate that persistent slot identity can emerge purely from an ordered slot architecture coupled with a non-contrastive predictive objective, where slot index $n$ binds to the same physical entity across independently encoded frames without requiring any auxiliary machinery. We introduce S$^2$-JEPA, an end-to-end, reconstruction-free world model that represents each frame as an ordered set of keypoint slots. Trained strictly from scratch without decoders or pretrained features, S$^2$-JEPA matches its single-vector baseline (LeWM) across standard benchmarks with fewer parameters and faster planning speed. Furthermore, this keypoint formulation resolves single-vector failure modes on multi-object environments and achieves remarkable visual robustness under out-of-distribution goal recoloring, offering an efficient and structurally interpretable path for latent-space planning.

## Summary (pipeline, original wording)

_No summary generated._
