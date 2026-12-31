# Video-as-Code: Compressing Videos into Executable Scene Programs

- Paper: [2612.49045](https://arxiv.org/abs/2612.49045v1)
- Authors: Yiyan Wang, Ziyue Zeng, Runwu Shi, Tetsuo Shibuya
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Computer graphics can render an entire video from a compact description of a moving scene. Recent advances in large language models (LLMs) enable coding agents to interpret visual scenes and generate code to recreate them. What if we used code to compress video? We present Video-as-Code (VaC), in which a coding agent first writes a program to reconstruct the scene in 3D and then compresses the program and its data under a given bit budget. We introduce a two-level optimization framework in which the agent revises the program structure and allocates bits, while gradients refine continuous scene parameters. To encode fine visual details efficiently, our differentiable shading module combines compact neural textures with a neural shader shared across the entire video. On UVG and HEVC-B at 0.010-0.015 bits per pixel, VaC achieves the lowest average LPIPS, DISTS, and FID among the evaluated methods, while surpassing GLC-Video, GVC-RT, and YODA by 3.48-4.14 dB in PSNR.

## Summary (pipeline, original wording)

_No summary generated._
