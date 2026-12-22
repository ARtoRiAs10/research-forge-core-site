# What Matters in Query-Agnostic Visual Token Compression

- Paper: [2612.35508](https://arxiv.org/abs/2612.35508v1)
- Authors: George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3557
- Topics: Computer Vision, Efficient LLMs, Evaluation & Benchmarks, Reinforcement Learning

## Abstract

Repeated questions about the same image call for visual evidence that can be compressed once and reused before the questions are known. Existing methods select tokens by attention or diversity, but the representations they use and the treatment of discarded tokens also affect the result. We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder. We compare representations, normalization and selection objectives, test alternatives to question-dependent policies, and study a uniform-mean variant of existing token-recycling mechanisms at fixed retained positions and cache size. Experiments on the development set show that representation can reverse selector rankings, while the reconstruction study finds gains for both selectors tested. An apparent advantage of one selector over another can therefore come from the representation, its normalization or the treatment of the discarded tokens, and evaluation on seven benchmarks documents the gains and losses of these choices.

## Summary (pipeline, original wording)

- **Problem:** We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder.
- **Method:** Existing methods select tokens by attention or diversity, but the representations they use and the treatment of discarded tokens also affect the result.
- **Key result:** We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35508v1

## Buildability

- Method family: attention
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Existing methods select tokens by attention or diversity, but the representations they use and the treatment of discarded tokens also affect the result.; We study these choices through controlled experiments on Qwen2.5-VL, comparing cache eviction after image prefill with token pruning before the decoder.; We compare representations, normalization and selection objectives, test alternatives to question-dependent policies, and study a uniform-mean variant of existing token-recycling mechanisms at fixed retained positions an
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
