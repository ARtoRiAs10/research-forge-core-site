# A Needle in a Haystack: Defending Federated Learning Backdoor Attacks via Orthogonal Subnetwork Pruning

- Paper: [2612.30664](https://arxiv.org/abs/2612.30664v1)
- Authors: Zihan Ma, Guangchi Liu, Xiangyu Xu, Shaofeng Li, Zhen Ling, Junzhou Luo
- Published: 2026-12-18 · Venue: IEEE INFOCOM 2026 - IEEE Conference on Computer Communications
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Federated Learning (FL) enables collaborative model training without exposing private data, but remains vulnerable to backdoor attacks, where malicious clients inject backdoor updates into the global model. Detecting such attacks is challenging due to the noisy and heterogeneous nature of benign updates obscuring backdoor patterns. To this end, we propose Peeler, a lightweight backdoor defense framework that accurately identifies backdoor by dynamically isolating normal model weights orthogonal to malicious ones within client-submitted updates. Peeler employs circuit discovery to prune subnetworks associated with the main task, and utilizes gradient-based layer selection to eliminate layers that are non-critical for backdoor objective adaptation. The remaining parameters are then flattened into feature vectors, enabling distance-based anomaly detection across client-submitted model updates. To validate Peeler, we perform a Neural Tangent Kernel (NTK)-based analysis, showing that Peeler effectively retains backdoor-relevant weights while filtering out benign ones. Experiments across diverse scenarios and recent defense benchmarks demonstrate the superiority of Peeler. Peeler reduces the Attack Success Rate (ASR) to 2.79\% on average, significantly outperforming the prior state-of-the-art defense (11.48\% for FLAME). Even under highly heterogeneous data distributions (with Dirichlet parameter $α= 0.3$), Peeler achieves an ASR of 10.4\%, compared to the prior state-of-the-art defense (27.3\% for FLTracer).

## Summary (pipeline, original wording)

_No summary generated._
