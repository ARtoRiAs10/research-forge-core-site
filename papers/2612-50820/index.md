# LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers

- Paper: [2612.50820](https://arxiv.org/abs/2612.50820v1)
- Authors: Muhan Xiao, Shijian Li
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Looped language models reuse the same layers across depth, allowing a speculative decoder to verify one block while drafting the next. Starting early requires anticipating how many proposals the verifier will accept and which token it will emit next. Guessing this boundary incorrectly wastes the draft, while waiting leaves less time to prepare it. We introduce LoopDive, a speculative decoder built on the observation that a boundary can be hard to predict yet easy to preserve. Many boundaries may be plausible even when their probabilities barely change with depth. LoopDive previews the boundary midway through a verification stage and drafts in the remaining calls. During sampling, it keeps the sampled boundary whenever its probability exceeds a retained uniform height, maximizing uninterrupted agreement across consecutive checks while preserving exact autoregressive sampling. With identical drafter weights and runtime on Huginn, geometric mean speedup over autoregressive sampling rises from $7.32\times$ for LoopMax to $8.80\times$ for LoopDive.

## Summary (pipeline, original wording)

_No summary generated._
