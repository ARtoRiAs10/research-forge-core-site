# AXEL: Axial Attention with Centered Linear Compensation for Efficient Video Diffusion

- Paper: [2612.41284](https://arxiv.org/abs/2612.41284v1)
- Authors: Junbo Niu, Zhongyue Shi, Pengyiang Liu, Yifei Xia, Jiepeng Zhou, Bohan Zeng, Jinhao Zhang, Penghao Zhao, Yuanbo Peng, Key Zhang, Wentao Zhang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Sparse attention reduces diffusion latency in long-sequence generation, but existing methods often cannot achieve very high sparsity at practical video sequence lengths, while their computational cost still scales quadratically. Some approaches further reduce computation by restricting attention to local windows, but the resulting artificial boundaries introduce visible grid-like artifacts and substantially degrade generation quality under resolution extrapolation. In this paper, we present AXEL, a lightweight dual-branch attention mechanism that achieves near-linear computational cost while preserving the generation quality and resolution extrapolation capability of full softmax attention. Its WHT branch factorizes three-dimensional self-attention into sequential one-dimensional softmax attention along the width, height, and temporal axes for video-wide information propagation, while a parallel Centered Linear branch provides direct low-rank global interactions to compensate for the expressiveness constraints of axial factorization. Additionally, to overcome the quality limitations of few-step models obtained by directly applying DMD after SFT, we introduce Short-Rollout Distillation (SRD), which aligns student and teacher denoising predictions at states visited during short student rollouts. This low-cost intermediate stage provides a stronger initialization for DMD and improves final generation quality. Finally, AXEL achieves up to a $92\times$ end-to-end denoising speedup over the 50-step dense-attention baseline while preserving generation quality and resolution extrapolation capability, and can denoise a Wan 2.1-14B-480p video in under 5 s on a single H800 GPU.

## Summary (pipeline, original wording)

_No summary generated._
