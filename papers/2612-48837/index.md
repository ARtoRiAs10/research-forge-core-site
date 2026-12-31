# Between Randomness and Meaning - Random projections are better than Self-Supervised Pretraining more often than you think

- Paper: [2612.48837](https://arxiv.org/abs/2612.48837v1)
- Authors: Arina Bazukina, Shirokikh Polina, Georgy Mamarin, Egor Surkov, Andrey Savochkin, Aleksei Shestov, Egor Shvetsov
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We demonstrate that randomly initialized encoders can outperform self-supervised pretrained models across five data domains, spanning vision, language, tabular data, time series, and event sequences. The extent to which self-supervised learning (SSL) improves downstream performance depends on the task, encoder architecture, and pretraining objective. Even when pretraining is beneficial, the gains are often modest. We further investigate what makes random representations competitive, examining the roles of feature dimensionality, task complexity, and architectural design. We find that random features are particularly competitive in classification tasks with few classes. However, their limitations become apparent when prediction requires capturing relationships within or between inputs, as illustrated by grammatical acceptability judgments and natural language inference. We also find that skip connections can substantially improve downstream performance at initialization. Controlled experiments further demonstrate how SSL can reduce the accessibility of task-relevant features and how skip connections can mitigate this effect. Finally, we show that neither SSL loss nor effective rank reliably identifies the best checkpoint for downstream tasks. Taken together, our findings suggest that the search for the best representation should begin at epoch zero.

## Summary (pipeline, original wording)

_No summary generated._
