# InkFlow: Beyond Style Transfer via Writing Flow Learning for Online Handwriting Generation

- Paper: [2612.39032](https://arxiv.org/abs/2612.39032v1)
- Authors: Wei Pan, Xuhan Zheng, Hiuyi Cheng, Dezhi Peng, Minghui Liao, Lianwen Jin
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Stylized handwriting generation aims to synthesize new content with specific writer characteristics from reference handwriting samples. Existing methods typically follow the style transfer paradigm, extracting content-independent style features from reference handwriting and fusing them with target text features to generate stylized handwriting. In contrast, we view handwriting style as being reflected in the consistent writing patterns of a writer across different texts. A complete text--trajectory pair thus provides a concrete realization of a writer's style under a given content condition. Based on this observation, we introduce writing flow, which characterizes handwriting through textual content and its corresponding handwritten realization rather than separately extracted style features. We propose InkFlow, a writing-flow learning framework for online handwriting generation. InkFlow employs a latent diffusion framework with a task-aware VAE to learn a content- and style-aware handwriting latent space, and a reference--target conditioned Diffusion Transformer to learn transferable writing patterns directly from complete handwriting demonstrations within a unified feature space. Furthermore, we introduce a writing-flow alignment objective to better preserve reference writing characteristics. Extensive experiments on the IAM-OnDB and OLHWDB-2.0-2.2 benchmarks demonstrate that InkFlow achieves strong performance in both content fidelity and writing style reproduction.

## Summary (pipeline, original wording)

_No summary generated._
