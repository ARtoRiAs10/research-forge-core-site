# SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation

- Paper: [2612.39464](https://arxiv.org/abs/2612.39464v1)
- Authors: Sicheng Yang, Hongqiu Wang, Haipeng Zhou, Fei Song, Jiashu Xu, Rui Tang, Long Bai, Guang Yang, Nassir Navab, Yike Guo, Lei Zhu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3767
- Topics: Evaluation & Benchmarks, Language Models, Computer Vision, Reinforcement Learning

## Abstract

Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary coordinates directly as text. Training and evaluation spanned 270 datasets across 12 imaging modalities. During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. We tested SegScale on 774,619 image-target pairs from 34 public subsets, 77 internal subsets and 24 external datasets. Our results suggest that larger models and more training data improve segmentation performance. We improved mask overlap through reinforcement learning and visualised how the model's attention shifted as it traced each boundary. SegScale demonstrated strong segmentation performance across all three benchmarks. By framing segmentation as next-token prediction, SegScale offers a simple and effective way to make segmentation a native capability of vision-language models, enabling it to benefit directly from advances in training, post-training and inference within the rapidly evolving large language model ecosystem.

## Summary (pipeline, original wording)

- **Problem:** Medical image segmentation involves outlining structures across diverse imaging modalities and organs.
- **Method:** We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary coordinates directly as text.
- **Key result:** Training and evaluation spanned 270 datasets across 12 imaging modalities.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39464v1
- **Key numbers:**
  - 270 reported value — Training and evaluation spanned 270 datasets across 12 imaging modalities. (source: https://arxiv.org/abs/2612.39464v1)
  - 12 reported value — Training and evaluation spanned 270 datasets across 12 imaging modalities. (source: https://arxiv.org/abs/2612.39464v1)
  - 3.62 reported value — During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. (source: https://arxiv.org/abs/2612.39464v1)
  - 16.15 reported value — During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. (source: https://arxiv.org/abs/2612.39464v1)
  - 246 reported value — During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. (source: https://arxiv.org/abs/2612.39464v1)
  - 774 reported value — We tested SegScale on 774,619 image-target pairs from 34 public subsets, 77 internal subsets and 24 external datasets. (source: https://arxiv.org/abs/2612.39464v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models.; We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary coordinates directly as text.; During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication.; We tested SegScale on 774,619 image-target pairs from 34 public subsets, 77 internal subsets and 24 external datasets.; We improved mask overlap through reinforcement learning and visualised how the model's attention shifted as it traced each boundary.; By framing segmentation as next-token prediction, SegScale offers a simple and effective way to make segmentation a native capability of vision-language models, enabling it to benefit directly from advances in training, 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
