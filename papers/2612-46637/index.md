# Understanding the Role of History in Time Series Foundation Models

- Paper: [2612.46637](https://arxiv.org/abs/2612.46637v1)
- Authors: Xilin Dai, Wanxu Cai, Boya Zhang, Chi Zhang, Qiang Xu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A time series foundation model can forecast across domains where the same recent trend calls for opposite predictions. Longer histories often help, but what does pretraining teach a model to do with them? We hypothesize that pretraining teaches a model to infer the current system's dynamics from past transitions. Its hidden states then guide forecasts at different current states. We test on intact histories from four held-out domains. Training a Transformer on three domains instead of one reduces mean error by 9.8% with paired histories and 13.6% after shuffling early segments during training. Pairing lowers error with both one and three training domains. In controlled systems, two groups of models learn from patterns with opposite correlations between pairs of states. The same history edit shifts the mean forecast difference at two other states in opposite directions. Regrouping the same training patterns changes both their span and their correlations. With explicit state bins, dense supervision and a shared lag, models trained on the wider sets cut next-step mean squared error by 22% on unseen patterns given 256 observations.

## Summary (pipeline, original wording)

_No summary generated._
