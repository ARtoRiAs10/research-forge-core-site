# Continuous Diffusion-based Raw Noise Augmentation for Image Denoising

- Paper: [2612.44835](https://arxiv.org/abs/2612.44835v1)
- Authors: Hao Wang, Fu-Jen Tsai, Yi-An Chen, Hsuan-Yu Shih, Hong-Yu Chen, Ting-Yu Liu, Chia-Wen Lin
- Published: 2026-12-28 · Venue: Proceedings of ACM Multimedia Asia (MMAsia '26), December 15-18, 2026, Hanoi, Vietnam. ACM, New York, NY, USA, 7 pages
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Image denoising aims to remove unwanted noise from captured images. Existing denoising models typically improve performance through sophisticated architectural designs. However, effective data augmentation methods for image denoising have been largely overlooked. Because camera ISO varies continuously in real-world imaging pipelines, while existing denoising datasets and methods typically assume discrete noise levels, we propose a novel noise augmentation method that models ISO-dependent noise in continuous space. We propose Continuous Diffusion-based Raw Noise Augmentation (CD-RNA) for raw image denoising, which generates dark frames conditioned on target ISO values to augment training data. CD-RNA implicitly models noise in a continuous space, enabling it to generate noise patterns at ISO values unseen during training. To this end, we propose a novel Recursive Gain Amplifier Module that guides the noise synthesis process for unseen ISO values and improves the quality of continuous noise modeling. By sampling across various ISO values, CD-RNA can generate diverse noise patterns to augment training datasets. Experimental results demonstrate that CD-RNA produces realistic noise patterns, thereby boosting the performance of state-of-the-art denoising models.

## Summary (pipeline, original wording)

_No summary generated._
