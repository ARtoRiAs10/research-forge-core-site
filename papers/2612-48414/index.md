# Look Back, Look Ahead: Learning When to Prepare and Respond in Streaming Video

- Paper: [2612.48414](https://arxiv.org/abs/2612.48414v1)
- Authors: Shiyue Zhang, Zhichao Huang, Changheng Cai, Song Ren, Yuan Fang, Wenxi Wu, Chaoyang Zheng, Cheng Zhang, Hongsen Liu, Yuchen Wang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A streaming video assistant may need to prepare a tool seconds before a worker asks for it. To anticipate that need, we learn a short-horizon latent world model. It predicts three possible paths, each linking visual features and interaction states one, two and four seconds ahead. Our Look Back, Look Ahead reader uses the history of each region to select which predictions matter now. Learning when to prepare poses a second problem. The reward for starting early depends on the action that follows. Our policy gradient estimator, CROSSCREDIT, compares candidate decisions under each sampled next action. It averages the advantages over all one-to-one matchings of adjacent responses without additional policy samples. For fixed responses and surrounding actions, we derive a closed-form decomposition of the advantage variance that crossing removes. Across 3,507 training blocks, individual action effects account for 94.97% of that variance. On FuGIBench, CROSSCREDIT improves over TURNWISE by 0.54 points (78.18 vs. 77.64) at equal sampling budgets with three pooled paths. With separate paths, the same frozen checkpoint scores 71.31 on OVO-Bench, 76.65 on StreamingBench and 52.27 on ProactiveVideoQA.

## Summary (pipeline, original wording)

_No summary generated._
