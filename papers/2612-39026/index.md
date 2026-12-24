# TES-Attn: Sparse Attention via Spatial Tessellation and Moment Matching

- Paper: [2612.39026](https://arxiv.org/abs/2612.39026v1)
- Authors: Hanxiao Sun, Mingxin Yang, Zebin He, Xintong Han, Chunchao Guo, Wenhan Luo
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion transformers enable detailed 3D and video generation, but long token sequences make dense attention a major inference bottleneck. Training-free sparse attention reduces computation by retaining selected interactions, yet existing methods face a tradeoff between selection cost and granularity, while coarse approximations of discarded tokens lose query-dependent value responses. We introduce TES-Attn, a training-free sparse attention framework that combines spatial token tessellation with joint key-value (KV) moment matching. Spatial tessellation organizes queries and keys into local groups and cells, enabling inexpensive global candidate retrieval followed by fine-grained token selection. For unselected tokens, joint K-V moment matching constructs two paired nodes per cell that capture key variation and its associated value variation, recovering a nonlinear, query-dependent response. Selected tokens and paired nodes share a single softmax, combining exact interactions with compact approximations of the remaining contributions. To reduce search cost, we reuse selected KV indices across denoising steps while recomputing attention weights and paired nodes from current features. Across the evaluated 3D and video generation settings, TES-Attn improves fidelity and reduces denoising latency relative to the compared sparse attention methods, achieving up to $1.61\times$ speedup over dense attention. Integrating block caching increases denoising speedup to $3.31\times$ on the same hardware, while eight-GPU parallel execution reaches up to $17.82\times$ relative to single-GPU dense inference.

## Summary (pipeline, original wording)

_No summary generated._
