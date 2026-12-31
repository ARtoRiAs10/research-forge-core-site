# tabrun: A Speedrun for Tabular Foundation Models

- Paper: [2612.48398](https://arxiv.org/abs/2612.48398v1)
- Authors: Markus Herre
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Pretraining is slow and expensive, and this slows down research on tabular foundation models. We present tabrun, a speedrun for these models. A run trains an in-context classifier from random weights, and it uses only synthetic tables. The clock stops when the model matches the average error of default CatBoost on 98 real classification tasks. The first record took 3.06 hours on two RTX PRO 6000 GPUs. The current record takes 139 seconds, which is 79 times faster. The current record needs 4.5 times fewer training steps, and each step takes 17.5 times less time. This report gives the rules, the nine records, and the changes that made the runs faster. The code, the logs and all records are public.

## Summary (pipeline, original wording)

_No summary generated._
