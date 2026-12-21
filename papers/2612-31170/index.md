# Easy Scaling with Batched Transformers

- Paper: [2612.31170](https://arxiv.org/abs/2612.31170v1)
- Authors: Yuhang Zhou, Jianyu Wang, Xiangjun Fan, Chong Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

## Summary (pipeline, original wording)

_No summary generated._
