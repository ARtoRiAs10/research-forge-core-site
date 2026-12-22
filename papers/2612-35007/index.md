# Flexible Reveal-Orders for Reinforcement Learning of Masked Diffusion Language Models

- Paper: [2612.35007](https://arxiv.org/abs/2612.35007v1)
- Authors: Fadhel Ayed, Tomás Hüttebräucker, Mohamed Sana, Nicola Piovesan, Tareq Si Salem, Antonio De Domenico
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Masked diffusion language models (MDLMs) have emerged as a promising alternative to autoregressive language models, motivating growing interest in reinforcement learning (RL) to improve their reasoning capabilities. RL for MDLMs, however, requires a tractable surrogate for the intractable order-agnostic likelihood, which marginalizes over a combinatorially large number of possible reveal orders. Existing approaches largely follow two strategies: ELBO-based methods optimize a tractable lower bound, while trajectory-based methods optimize the likelihood along a selected denoising trajectory. In this work, we provide a unified view of these approaches through the distribution over reveal orders underlying the log-likelihood gradient. Specifically, we show that the exact log-likelihood gradient is an average of per-order gradients under the posterior distribution over reveal orders, while ELBO-based and trajectory-based methods correspond to two extremes: a uniform distribution and a Dirac distribution concentrated on a single order, respectively. Motivated by this perspective, we introduce a flexible family of confidence-based distributions over reveal orders that interpolates between these extremes, retaining broad coverage over possible orders while concentrating more weight on plausible ones. Our approach can be integrated into existing RL methods without additional model evaluations. Across mathematical reasoning and planning tasks, confidence-based order measures improve both ELBO-based and trajectory-based RL baselines in most settings under held-out checkpoint selection.

## Summary (pipeline, original wording)

_No summary generated._
