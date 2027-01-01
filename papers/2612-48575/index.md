# Adapt Part of the Way: Class Text as a Prior for Few-Shot Self-Supervised Vision Models

- Paper: [2612.48575](https://arxiv.org/abs/2612.48575v1)
- Authors: Daniel Shalam, Simon Korman
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #9 · Score: 0.3802
- Topics: Computer Vision, Language Models, Evaluation & Benchmarks, Multimodal

## Abstract

Few-shot classification with vision-language models is dominated by jointly trained encoder pairs such as CLIP, whose shared space allows an image to be compared directly with text. Self-supervised vision encoders such as DINOv3 now give stronger visual representations than the CLIP image tower, but they have no text tower: they are adapted from the support images alone and ignore the class name, a prior about the class that does not depend on which, or how many, support images are available. We introduce TAP (Text-Anchored Partial transport), which supplies this prior to a self-supervised encoder using only few-shot supervision. TAP aligns the class-name embeddings of an independently pre-trained text encoder to the visual space with a closed-form orthogonal alignment estimated from the support prototypes, trains a lightweight residual map from support images onto their aligned class names, and applies the map only part of the way at inference: the query moves a fraction of the way toward the map's output while each class name moves the complementary fraction toward its support mean. Adapting part of the way is what makes the learned map useful. On ImageNet, its distribution-shifted variants and the standard 11-dataset few-shot benchmark, TAP outperforms a linear probe, by 10.0 points at 1 shot on ImageNet, with the largest gains in the low-shot regime and under distribution shift, with frozen encoders, a single short training run and no validation labels. Text-only encoders also supply this prior, which on ImageNet strengthens with their size, while text encoders trained with images, such as CLIP and SigLIP2, provide the strongest prior at low shot. Class names are thus a valuable source of accuracy, and TAP delivers it at negligible inference cost. Code is available at https://github.com/DanielShalam/TAP.

## Summary (pipeline, original wording)

- **Problem:** Few-shot classification with vision-language models is dominated by jointly trained encoder pairs such as CLIP, whose shared space allows an image to be compared directly with text.
- **Method:** We introduce TAP (Text-Anchored Partial transport), which supplies this prior to a self-supervised encoder using only few-shot supervision.
- **Key result:** Self-supervised vision encoders such as DINOv3 now give stronger visual representations than the CLIP image tower, but they have no text tower: they are adapted from the support images alone and ignore the class name, a prior about the class that does not depend on which, or how many, support images are available.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48575v1
- **Key numbers:**
  - 11 reported value — On ImageNet, its distribution-shifted variants and the standard 11-dataset few-shot benchmark, TAP outperforms a linear probe, by 10.0 points at 1 shot on ImageNet, with the largest gains in the low-s (source: https://arxiv.org/abs/2612.48575v1)
  - 10.0 reported value — On ImageNet, its distribution-shifted variants and the standard 11-dataset few-shot benchmark, TAP outperforms a linear probe, by 10.0 points at 1 shot on ImageNet, with the largest gains in the low-s (source: https://arxiv.org/abs/2612.48575v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Few-shot classification with vision-language models is dominated by jointly trained encoder pairs such as CLIP, whose shared space allows an image to be compared directly with text.; We introduce TAP (Text-Anchored Partial transport), which supplies this prior to a self-supervised encoder using only few-shot supervision.; On ImageNet, its distribution-shifted variants and the standard 11-dataset few-shot benchmark, TAP outperforms a linear probe, by 10.0 points at 1 shot on ImageNet, with the largest gains in the low-shot regime and under; Text-only encoders also supply this prior, which on ImageNet strengthens with their size, while text encoders trained with images, such as CLIP and SigLIP2, provide the strongest prior at low shot.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
