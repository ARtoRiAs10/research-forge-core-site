# Shallow-Wide Fine-Tuning for Continual Learning with Pre-Trained Models

- Paper: [2612.30871](https://arxiv.org/abs/2612.30871v1)
- Authors: Aojun Lu, Tao Feng, Yanan Sun
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3275
- Topics: Theory, Language Models, Evaluation & Benchmarks, Efficient LLMs

## Abstract

Full fine-tuning of Pre-Trained Models (PTMs) on continually arriving downstream tasks often leads to catastrophic forgetting. Existing PTM-based Continual Learning (CL) methods typically freeze the backbone and attach auxiliary modules to preserve previously learned knowledge. However, frozen representations limit plasticity under large distribution shifts, and auxiliary modules incur additional inference overhead. To address these limitations, we propose Shallow-Wide Fine-Tuning (SW-Tune), which enables stable backbone updates without any auxiliary components. Inspired by the empirical insight that shallow-and-wide architectures exhibit inherently greater resilience to forgetting than deep-and-narrow ones, SW-Tune introduces a principled optimization framework that modulates the gradient subspace of a deep PTM to emulate shallow-and-wide learning dynamics without physical architectural changes. Specifically, periodic block freezing restricts trainable parameters to an equidistant, sparse subset of blocks, functionally reducing the effective trainable depth. Simultaneously, gradient spectral flattening regularizes the singular-value spectrum of layer-wise gradients, compelling parameter updates to span a broader orthogonal subspace, thereby expanding the effective capacity width. Extensive experiments demonstrate that SW-Tune outperforms existing PTM-based CL methods while introducing no additional inference overhead. Code is available at https://github.com/byyx666/SW-Tune

## Summary (pipeline, original wording)

- **Problem:** However, frozen representations limit plasticity under large distribution shifts, and auxiliary modules incur additional inference overhead.
- **Method:** To address these limitations, we propose Shallow-Wide Fine-Tuning (SW-Tune), which enables stable backbone updates without any auxiliary components.
- **Key result:** Extensive experiments demonstrate that SW-Tune outperforms existing PTM-based CL methods while introducing no additional inference overhead.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, frozen representations limit plasticity under large distribution shifts, and auxiliary modules incur additional inference overhead.; To address these limitations, we propose Shallow-Wide Fine-Tuning (SW-Tune), which enables stable backbone updates without any auxiliary components.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30871v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address these limitations, we propose Shallow-Wide Fine-Tuning (SW-Tune), which enables stable backbone updates without any auxiliary components.; Inspired by the empirical insight that shallow-and-wide architectures exhibit inherently greater resilience to forgetting than deep-and-narrow ones, SW-Tune introduces a principled optimization framework that modulates t; Simultaneously, gradient spectral flattening regularizes the singular-value spectrum of layer-wise gradients, compelling parameter updates to span a broader orthogonal subspace, thereby expanding the effective capacity w
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
