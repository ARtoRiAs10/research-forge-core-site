# SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting

- Paper: [2612.37051](https://arxiv.org/abs/2612.37051v1)
- Authors: Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A Gaussian with zero gradient can still move under Adam because its momentum persists. This motion complicates sparse optimization in Gaussian splatting, where the renderer needs the geometry to decide which Gaussians are visible. We introduce \textbf{\method{}}, which represents each geometric parameter by the value it would approach if all future gradients vanished. In these \emph{equilibrium coordinates}, the renderer can test visibility without updating inactive geometry. Rendering from the new coordinates changes the gradients seen during training. We retain dense Adam for opacity to avoid premature pruning after resets and update spherical harmonic coefficients using only second moments. Across 11 public 3D Gaussian splatting scenes, \method{} in FP32 reduced mean training time from 1,024 to 844 seconds, with mean PSNR of 28.180 versus 28.135\,dB for dense Adam. On an aerial scene with 28.33 million Gaussians, \method{} with stochastically rounded BF16 appearance moments reduced training time by 31.6\% and peak allocated GPU memory by 20.3\% relative to dense Adam, with a 0.011\,dB drop in PSNR.

## Summary (pipeline, original wording)

_No summary generated._
