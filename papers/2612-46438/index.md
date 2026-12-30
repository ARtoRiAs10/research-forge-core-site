# Augmented Satellite Image Change Detection with Disentangled Invertible Networks

- Paper: [2612.46438](https://arxiv.org/abs/2612.46438v1)
- Authors: Hichem Sahbi
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper introduces a label-efficient data augmentation framework for satellite image change detection based on disentangled invertible neural networks. To maximize the utility of scarce labeled data, our framework projects bi-temporal imagery from an input (ambient) space into a structured latent space decomposed into three distinct subspaces: relevant changes, irrelevant variations, and invariant scene content. Leveraging exact invertibility and causal conditioning, we introduce two targeted augmentation operators strictly within the change subspaces while preserving the intrinsic scene content: (i) adversarial perturbation, which synthesizes hard samples to refine the learned change detection criteria, and (ii) crossover, which swaps invariant scene representations across samples to transfer observed changes onto new bi-temporal scenes. Mapping these augmented latent representations back into the ambient space substantially enriches the training distribution while preserving ground-truth labels. Extensive experiments on challenging change detection data demonstrate that our approach outperforms baselines and related methods.

## Summary (pipeline, original wording)

_No summary generated._
