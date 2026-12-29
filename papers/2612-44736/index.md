# Testing rates for rotary transformers

- Paper: [2612.44736](https://arxiv.org/abs/2612.44736v1)
- Authors: Byeongchan Lee
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study the worst-case discrepancy left undetected when two causal transformers with rotary position embeddings are compared on every word of length at most $N$. For fixed depth $D$ and bounded parameters, the testing deficit is $O((1+\log L_N)^{D-1}/L_N)$, where $L_N$ is an explicit Diophantine statistic of the frequencies. For periodic rotations, including no rotation, the exact order is $(1+\log N)^{D-1}/N$. For suitable capped architectures with one layer and one irrational frequency of irrationality exponent $μ$, the polynomial testing exponent is $\min\{1,2/(μ-1)\}$. Some fixed architectures with irrational rotations have no polynomial testing rate. The bounds also give a polynomial separation between standard rotary frequencies and periodic rotations for suitable capped architectures. A complementary minimax theorem determines testing and uniform recovery rates for network classes with a prescribed concave modulus. Its lower bound is realized by decoders with identical short-word outputs.

## Summary (pipeline, original wording)

_No summary generated._
