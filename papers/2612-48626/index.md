# Toward Faithful Surgical World Models: Co-Evolving State and Video via Bidirectional Coupling

- Paper: [2612.48626](https://arxiv.org/abs/2612.48626v1)
- Authors: Junhao Wu, Huahui Yi, Rui Wu, Guo Li, Haodong Cui, Runzhe Zhan, Hao Wu, Kun Wang, Qiankun Li, Linsey Pang, Ravid Shwartz-Ziv, Yang Liu, Yu Cheng
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Surgical world models learn environmental dynamics to predict the consequences of surgeons' actions. Accurate surgical simulation requires precise prediction of instrument motion and tissue deformation, whereas the same scene state may admit diverse visual appearances. To reconcile these distinct modeling requirements, we propose SurgDuo, a surgical world model that decouples scene dynamics from visual appearance through deterministic state regression and conditional video sampling. A hybrid state representation combines explicit instrument masks and scene depth with latent JEPA features to capture complementary geometric and dynamic information. Through bidirectional coupling, the state and video world models co-evolve to maintain consistency between predicted states and generated observations. On clinical recordings, SurgDuo outperforms three public surgical world models across all nine metrics. Compared with its video-only backbone, it improves instrument consistency by 14% and tissue tracking by 25%, while reducing perceptual error by 13%. Across four external datasets, tissue tracking performance nearly doubles without additional training. The learned state further enables controllable generation and integration with physics engines.

## Summary (pipeline, original wording)

_No summary generated._
