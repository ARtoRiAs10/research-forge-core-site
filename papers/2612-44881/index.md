# PACES: Probabilistic Amortized Completion via Energy-Score Guidance for Time Series with Frozen Diffusion Models

- Paper: [2612.44881](https://arxiv.org/abs/2612.44881v1)
- Authors: Yilie Huang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study probabilistic imputation and completion of partially observed time series with pretrained diffusion models. Since a partial observation is often consistent with several plausible trajectories, the natural target is the conditional distribution of the missing values, but guidance methods are usually trained with pointwise reconstruction losses that favor a single completion. In this paper, we propose Probabilistic Amortized Completion via Energy-Score Guidance (PACES), which keeps the pretrained model frozen and learns a small reusable guidance module offline with a strictly proper objective estimated without bias from as few as two generated trajectories, so that no instance-specific optimization is needed at deployment. We prove that pointwise squared error collapses the optimal distribution to the conditional mean, whereas our objective identifies the true conditional distribution, and we establish guarantees for finite-ensemble learning and controller approximation. On synthetic systems whose conditional distributions are known exactly, PACES recovers the multimodal uncertainty that pointwise training misses. On environmental sensing, household energy, and traffic benchmarks with three training seeds, it attains the best value among methods that reuse the same pretrained model in 48/48 comparisons under four distributional scores, including for missing blocks longer than those seen in training. Reusable distributional guidance offers a principled middle ground between training-free conditioning and task-specific retraining.

## Summary (pipeline, original wording)

_No summary generated._
