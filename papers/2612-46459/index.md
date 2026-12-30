# DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution

- Paper: [2612.46459](https://arxiv.org/abs/2612.46459v1)
- Authors: Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Panoramic images and videos have two distinctive geometric properties under equirectangular projection (ERP). Horizontal periodicity connects the left and right image boundaries, while latitude-dependent distortion changes the apparent shape of local structures. Together, these properties make fine details difficult to match and recover. How can we exploit this geometry while preserving the reconstruction ability of existing super-resolution (SR) models? We introduce DCR-360, a lightweight, plug-and-play adapter for compressed omnidirectional SR. Given a model's RGB prediction and three decoded frames, DCR-360 uses periodic ERP to match details across the seam and local tangent views to reduce distortion. It retains both matches and samples two additional points along the shorter wrapped path between them. A shared network compares the resulting observations with the RGB prediction to estimate a correction specific to that output. The adapter requires no access to the model's internal features or weights. With fewer than 0.15M additional trainable parameters, DCR-360 improves Y-PSNR by 0.221--0.376 dB across all 48 image SR settings on ODVista20 and OpenSAL100. At each compression level, the adapter trained on SwinIR transfers to four video SR models without retraining, yielding gains of 0.221--0.334 dB on short temporal windows.

## Summary (pipeline, original wording)

_No summary generated._
