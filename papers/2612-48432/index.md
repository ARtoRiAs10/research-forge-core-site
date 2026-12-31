# PhysCache: Training-Free Physics-Aware KV Cache Compression for Spatiotemporal Forecasting

- Paper: [2612.48432](https://arxiv.org/abs/2612.48432v1)
- Authors: Keonvin Park, Yeonseok Lee
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Transformer-based spatiotemporal forecasting models have demonstrated substantial potential for learning complex physical dynamics, yet their deployment remains constrained by the growing memory and computational costs of key-value (KV) caches during long-horizon autoregressive inference. Existing KV cache compression methods predominantly rely on attention statistics, token recency, or representation redundancy, without explicitly considering underlying physical dynamics. Consequently, they may discard physically informative representations essential for accurate long-term forecasting. We propose PhysCache, a training-free physics-aware KV cache compression framework that incorporates physical inductive biases into inference-time memory management without modifying model parameters or requiring additional training. PhysCache integrates temporal variations, spatial gradients, governing-equation residuals, and attention-based relevance to selectively retain physically informative tokens under constrained memory budgets. By accounting for the dynamical significance of historical representations, PhysCache aims to preserve predictive accuracy and physical consistency while reducing memory consumption and attention computation. The framework operates on pretrained causal spatiotemporal Transformers without additional training or architectural modification. We establish an evaluation framework across diverse physical systems to investigate accuracy-efficiency trade-offs under varying cache budgets, focusing on long-horizon forecasting, physical consistency, and computational scalability. By extending physical inductive biases from training-time learning to inference-time resource allocation, PhysCache introduces a new perspective on efficient scientific machine learning, in which physical knowledge guides not only what neural networks learn but also what they remember during inference.

## Summary (pipeline, original wording)

_No summary generated._
