# Physics-Guided Parameter-Efficient Visible-to-Infrared Image Translation with Dual Inference Calibration

- Paper: [2612.41124](https://arxiv.org/abs/2612.41124v1)
- Authors: Jingqi Hou, Yongjian Deng
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Adapting a large RGB-to-infrared generator to multiple domains can duplicate model weights, while differences in image brightness can obscure errors in scene structure. We introduce PGC-IR, a physics-guided controller for infrared translation. A frozen thermal decomposition network (NTeV) supervises a ControlNet-XS branch on a shared, frozen SDXL backbone. Each domain adds 20.18M trainable parameters and 77.3 MiB of weights. We select guidance on validation pairs, then fit an affine correction to the decoded intensities. On KAIST, this correction alone raises PSNR from 12.28 to 20.52 dB. On FLIR, it changes PSNR by less than 0.02 dB. Among the methods compared, PGC-IR achieves the lowest FID on FLIR (57.51, raw; 889 test pairs) and KAIST (49.50, calibrated; 2,000 test pairs). PID leads on KAIST in PSNR, SSIM, and LPIPS. Among FLIR objects detected in both real modalities, a frozen detector recovers 77.42% of large objects but only 9.18% of small ones in raw translations. This scale gap shows why distributional similarity and object recovery warrant separate evaluation.

## Summary (pipeline, original wording)

_No summary generated._
