# Region-Weighted Full-Volume 3D Regression for Medical Image Translation Across Contrast, Modality, and Sequence

- Paper: [2612.46702](https://arxiv.org/abs/2612.46702v1)
- Authors: Shao-Yang Hung, Chia Hsuan Chang, Zolnamar Dorjsembe, Furen Xiao
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Despite recent advances in medical image translation, achieving consistent performance across different imaging tasks and anatomical regions remains a major challenge. While diffusion models have become a leading approach to medical image synthesis, we investigate whether a single, simpler framework can achieve better synthesis accuracy and downstream segmentation performance across diverse medical image translation tasks without task-specific modifications. We propose a region-weighted 3D framework for medical image translation, designed to accommodate diverse translation tasks, including contrast, modality, and sequence translation. Experiments on seven test sets from four datasets covering five anatomical regions demonstrate consistent improvements over three diffusion- and flow-based baselines. Our method achieves a PSNR of 27.2 versus 25.1 dB for contrast synthesis and reduces CT synthesis MAE from 97 to 77 HU for the brain, from 106 to 74 HU for the pelvis, and from 159-195 to 126-147 HU for the head and neck, thorax, and abdomen. Beyond image synthesis accuracy, our method also improves downstream segmentation performance. White matter hyperintensity segmentation using synthetic FLAIR achieves a Dice score of 0.51 versus 0.36 (real FLAIR: 0.79) on 110 test cases. Brain tumour segmentation trained solely on synthetic images achieves a Dice score of 0.54 versus 0.38 (real T1CE: 0.65). These findings demonstrate that a single, simpler framework outperformed the three diffusion and flow baselines we evaluated across diverse medical image translation tasks while better preserving information relevant to downstream segmentation, reducing the need for complex and task-specific model designs. Code is available at https://github.com/NTUmdi-IMDL/W4.

## Summary (pipeline, original wording)

_No summary generated._
