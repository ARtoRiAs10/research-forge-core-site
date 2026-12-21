# OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal Videos

- Paper: [2612.30684](https://arxiv.org/abs/2612.30684v1)
- Authors: Zhiruo Zhou, Zelin Li, Xiwen Chen, Kangkang Dong, Xiaojun Zhu, Houde Liu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Unified omni-modal language models store dense audio streams and sparse video frames in a shared key-value (KV) cache. Existing training-free compressors only prune cached tokens and cannot recover missed visual details. Across three model generations, white-box probes and random-eviction controls reveal the bottleneck: audio tokens occupy 61.9% to 77.8% of audio-visual slots and proportionally crowd out visual attention. To reverse this trade-off, we propose OmniRefill, a training-free framework for active KV budget reallocation. OmniRefill drops low-importance audio tokens in place, refills freed slots with dense local frames in monotonic order, and merges global and local predictions via inverse-entropy fusion. Across three benchmarks, OmniRefill surpasses full-KV accuracy at 0.835x active KV and gains +4.52 points on long videos using only 0.449x KV. It also outperforms three recent omni-modal compressors across all twelve matched-budget settings and accelerates a 30B MoE cascade by 1.42x-1.73x with comparable accuracy.

## Summary (pipeline, original wording)

_No summary generated._
