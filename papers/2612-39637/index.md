# SPAR: Learning VLM Risk from Structured Peer Agreement

- Paper: [2612.39637](https://arxiv.org/abs/2612.39637v1)
- Authors: Yuyang Liu, Meng Cao, Jian Zhang, Haoze Zhao
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision--language models can be confidently wrong, and their confidence scales transfer poorly across architectures and tasks. We study fixed-focal selective prediction, where heterogeneous peers help decide whether to accept or abstain on the fixed answer of a designated model (the focal VLM). Common multi-VLM uncertainty scores compress this evidence into scalar agreement, even though the same mean disagreement can arise when peers agree with one another but oppose the focal answer, or when they disagree among themselves. We introduce SPAR, a Structured Peer-Agreement-based Risk estimator for fixed-focal selective prediction. It decomposes focal disagreement into focal isolation and peer ambiguity, and combines this decomposition with relative peer confidence. Percentile-rank alignment makes continuous features comparable across models and datasets, allowing a single risk scorer to be applied unchanged across different settings. Across five focal VLMs and three multimodal benchmarks, SPAR achieves the best aggregate AURC and consistently outperforms the evaluated peer-based and repeated-sampling alternatives. Under simultaneous model-family and dataset shift, it reduces macro-AURC by 7.05% over the strongest baseline (Consensus Entropy), with gains in every setting, while achieving up to a $10.1\times$ generation-time speedup over the strongest repeated-sampling comparison. Structured peer agreement thus provides a transferable signal for selective VLM prediction. We have released the code at https://github.com/Leo-Yuyang/SPAR.

## Summary (pipeline, original wording)

_No summary generated._
