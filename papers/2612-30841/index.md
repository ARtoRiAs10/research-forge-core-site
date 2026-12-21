# EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding

- Paper: [2612.30841](https://arxiv.org/abs/2612.30841v1)
- Authors: Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A key-value (KV) cache stored remotely must be sent over links whose bandwidth differs between requests. Entropy-coded KV codecs such as CacheGen and KVTC fix their rate at encoding, so serving several rates means storing several copies. EmbedKV is an embedded transform codec that encodes a KV cache once. It decorrelates the channels of all layers with a Karhunen-Loeve transform, weights the distortion by the measured sensitivity, and entropy codes the coefficients as dead-zone bit planes on the GPU. The bit planes are ordered by rate-distortion slope as in JPEG 2000, so the complete segments of any prefix decode to a lower-rate cache. On eight LongBench tasks with Qwen2.5-7B and Llama-3.1-8B, one stream is statistically indistinguishable from the BF16 score from 0.5 bits per element (bpe, 32x) and keeps 95% of it at 0.13-0.24 bpe (67-123x). At 0.25 bpe it scores 57.5 and 60.9, on par with KVTC at twice the rate (57.9 and 60.3 at 0.51 and 0.52 bpe). On two vision-language models it is at most one point below BF16 at 0.25 bpe on seven of eight model-dataset pairs. A 31.5k-token context reaches its first token in 0.09 s at 10 Gbit/s, versus 0.96 s for recomputation.

## Summary (pipeline, original wording)

_No summary generated._
