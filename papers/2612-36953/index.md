# FuturePS: Source-Level Causal Patch Sampler for Efficient Active Video Perception

- Paper: [2612.36953](https://arxiv.org/abs/2612.36953v1)
- Authors: Huixing Zhu, Yuhan Bao, Hao Shi, Kaiwei Wang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Streaming video perception is increasingly important for smart consumer devices, including wearable assistants and networked cameras. However, conventional video pipelines densely capture and process redundant visual information, incurring substantial sensing, computational, and transmission overhead. To address this limitation, we introduce FuturePS, a lightweight causal patch sampler that couples sparse video acquisition with downstream visual understanding. At each decision timestep, FuturePS obtains a sparse preview of the incoming video and combines observed changes with historical visual feature memory to identify informative patches for subsequent acquisition. This enables fine-grained, task-driven sampling under strict acquisition causality. Remarkably, experimental results demonstrate the effectiveness and generalization of FuturePS. On Something-Something v2, FuturePS retains 97.6% of full-token accuracy with VideoMAE at a patch drop ratio of 70%, while reducing FLOPs by 73.8%. Besides, it retains 98.6% of full-token accuracy with Qwen2.5-VL-3B at a patch drop ratio of 80% on VideoMME, while achieving a $6.77\times$ speedup in LLM prefill. Furthermore, the integration with an active sparse video capture system further validates the feasibility of a unified pipeline from sparse video acquisition to downstream sparse video understanding, where the token drop ratio directly translates into actual transmission bandwidth savings, moving towards an active perception paradigm.

## Summary (pipeline, original wording)

_No summary generated._
