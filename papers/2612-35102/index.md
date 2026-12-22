# Post-Training Loops Work in Hybrid LLMs

- Paper: [2612.35102](https://arxiv.org/abs/2612.35102v1)
- Authors: Binghui Xie, Yangkai Wei, Peiran Dong, Tianyi Zhang, Haoxiang Yang, Qixiong Jiang, Yifan Chang, Zexi Li, Kaiwen Zhou, Yinchuan Li
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Looped Transformers spend more compute per token by reusing layers. Can a pretrained model learn to reason better by running its middle layers twice? We show that post- training alone is enough on 9B and 27B hybrid models. We train the shared middle layers, freeze the surrounding layers, and use a small gate to control what the first pass sends to the second. On math and science problems where both runs use exactly 1,024 thinking tokens, looping beats matched single-pass models by 4.8 percentage points on 9B and 4.7 on 27B. With a 65K generation budget, our 27B model scores 88.3% across math, science, and code, up from 86.0% for the pretrained model, with 50% fewer thinking tokens on average. On 9B, keeping separate recurrent states but sharing one attention cache preserves 91% of the second-pass gain at equal thinking length, with no retraining and no extra attention KV memory per token

## Summary (pipeline, original wording)

_No summary generated._
