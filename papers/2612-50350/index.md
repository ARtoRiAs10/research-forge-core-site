# Marginal-Preserving Latent Coupling for Reconstructing Arousal Trajectories

- Paper: [2612.50350](https://arxiv.org/abs/2612.50350v1)
- Authors: Bin Wen, Xinyu Li
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Two models can agree on the probability of every adjacent pair of arousal ratings yet disagree on how long a high rating persists. We measure how much these differences matter when reconstructing one observer's missing ratings between two anchors. Our method couples an ordinal decoder's predictions through two latent variables shared across the gap, one for rating level and one for switching propensity. Matrix scaling preserves the distribution at every position. We project the coupled law onto chains that match progressively longer blocks of ratings and compare their probabilities for the recorded paths. For twelve missing ratings in improvised IEMOCAP dialogue, the coupled law reduces joint log loss by 0.340 nats per path relative to the pair-matched chain (95% interval 0.254-0.429), with gains in all five sessions. In an exploratory analysis, matching every consecutive triple still leaves a gain of 0.182 nats. Exploratory comparisons under the chosen coupling strengths yield larger matched gains for the level-only model in both speech genres and for the switching-only model in K-EmoCon debates. In debates, changes to adjacent probabilities offset most of the gain from longer histories.

## Summary (pipeline, original wording)

_No summary generated._
