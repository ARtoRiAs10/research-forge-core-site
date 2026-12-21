# A Single Label is All You Need: Density-based Label Propagation on Vision Transformer Embeddings

- Paper: [2612.30763](https://arxiv.org/abs/2612.30763v1)
- Authors: Sebastian Salwig, Till Kahlke, Jörg Lücke
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We address the task of image classification with extremely few labels by combining state-of-the-art graph-based semi-supervised learning (GSSL) with state-of-the-art self-supervised image embeddings. Concretely, we employ an ensemble approach based on a GSSL method that constructs sparse graphs for label propagation on flexible mixtures of factor analyzers. To obtain high-quality embeddings, we leverage recent self-supervised vision transformers, particularly DINOv3. Our approach combines large-scale representations learned by two different model architectures, comprising up to 840 M parameters for DINOv3 and up to 717 M parameters for an ensemble of GSSL models. Nevertheless, learning remains highly efficient, as DINOv3 is applied with frozen parameters and the GSSL ensemble is trained via sublinear variational optimization. For instance, training on ImageNet-1k requires fewer than ten GPU hours. We evaluate our approach on four standard computer vision benchmarks (CIFAR-10, CIFAR-100, STL-10, and ImageNet-1k) at the natural limit of one label per class as well as in settings with few labels per class. Across all four benchmarks, we report new state-of-the-art results. On ImageNet-1k with just five labels per class, our method obtains Top-1 and Top-5 error rates below 20 % and 6 %, respectively. On CIFAR-10 with only one label per class, our approach is the first to achieve a median error rate below 1 %.

## Summary (pipeline, original wording)

_No summary generated._
