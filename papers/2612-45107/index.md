# MontageBridge: Test-Time Neural Response Harmonization for Cross-Dataset EEG-to-Image Retrieval

- Paper: [2612.45107](https://arxiv.org/abs/2612.45107v1)
- Authors: Yihang Zou, Junpeng Tan, Chunmei Qing, Ruixi Liang, Haichuan Wei, Gao Wu, Wanxiang Luo, Haodong Li, Xiangmin Xu, Yefeng Zheng
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Differences across participants and electroencephalography (EEG) systems induce substantial cross-dataset distribution shifts, hindering EEG-to-image retrieval. The challenge is to reduce domain shifts shared across stimuli while retaining the neural cues that distinguish semantically related images from visually similar distractors. To address these challenges, we propose MontageBridge, a test-time neural response harmonization framework for cross-dataset EEG-to-image retrieval. Its plug-and-play waveform corrector estimates batch-shared temporal and channel-mixing coefficients from unlabeled target EEG to mitigate domain shifts before encoding. To preserve semantic discriminability, we introduce cross-image shared perturbation learning, which estimates corrections and supervises retrieval on disjoint image sets subjected to identical perturbations. This encourages the correction of shared domain shifts while preserving stimulus-specific neural representations, enabling test-time adaptation without parameter updates. Combined with statistical STAGE, MontageBridge improves 200-way Top-1 retrieval accuracy from 10.40% to 16.30% when transferring from THINGS-EEG2 to Alljoined and from 8.15% to 24.10% in the reverse direction using pooled queries. Top-5 accuracy rises from 25.83% to 36.15% and from 27.00% to 52.45%, respectively.

## Summary (pipeline, original wording)

_No summary generated._
