# Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems

- Paper: [2612.39524](https://arxiv.org/abs/2612.39524v1)
- Authors: Johannes Hertrich, Erich Kobler, Lisa Krimbacher, Sebastian Neumayer
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the corresponding data term and fitting two scalar hyperparameters, namely the noise level $σ$ and the regularization strength $λ$. With just 1-2M parameters, it is competitive on image restoration tasks, and clearly outperforms recent plug-and-play and end-to-end models on MRI, CT and non-linear problems. Moreover, fine-tuning on noisy measurements with a SURE-based loss improves performance further.

## Summary (pipeline, original wording)

_No summary generated._
