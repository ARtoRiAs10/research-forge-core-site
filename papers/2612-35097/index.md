# GazeLIFT: Gaze-Guided Few-Shot Adaptation for Medical Image Segmentation

- Paper: [2612.35097](https://arxiv.org/abs/2612.35097v1)
- Authors: Mohammed Oussama Benyahia, Marouane Tliba, Mohamed Amine Kerkouri, Taifour Yousra, Bin Wang, Zuheng Ming, Azeddine Beghdadi, Alessandro Bruno, Ulas Bagci, Aladine Chetouani
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Expert gaze guides target localization but does not delineate boundaries, particularly in low-contrast medical images. Training-free feature refinement does not learn task-specific transformations of pretrained representations. We propose GazeLIFT, a gaze-guided, parameter-efficient adaptation framework that combines semantic conditioning with wavelet-based image-detail fusion. Expert fixations guide foreground--background feature contrast across multiple depths of a frozen DINOv3 encoder, while a learnable lifting-wavelet transform followed by fixed average pooling provides complementary spatial detail during decoding. Experiments on Kvasir-SEG and NCI-ISBI show that GazeLIFT outperforms the existing state-of-the-art methods achieving 93.35% and 89.24% mean Dice, respectively, with only 0.82 million trainable parameters, excluding the frozen encoder. Notably, in the few-shot setting, GazeLIFT achieves mean Dice scores of 83.16% and 80.85% using only nine training masks on Kvasir-SEG and six on NCI-ISBI, respectively, demonstrating its effectiveness under extremely limited training annotations. Code, implementation and Demo are available at on Hugging Face https://github.com/MohammedOussamaBEN/GazeLIFT

## Summary (pipeline, original wording)

_No summary generated._
