# CASS: Critical-Path-Aware Scheduling for Self-Speculative Decoding in Looped Language Models

- Paper: [2612.46493](https://arxiv.org/abs/2612.46493v1)
- Authors: Xinpei Gao
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Looped language models scale effective depth and latent reasoning by reusing shared Transformer blocks, but sequential per-token recurrence severely bottlenecks autoregressive decoding. Self-speculative decoding pipelines candidate tokens across positions and depths; however, indiscriminately expanding execution batches wastes compute on rejected branches and inflates per-step latency. We propose CASS (Critical-Path-Aware Scheduling for Self-Speculative Decoding), an online framework that couples feedback-driven candidate lifecycle management with cost-aware speculative allocation. Across calls, CASS preserves cached hidden and KV states via reversible subtree pausing and defers suffix retrieval to the next executable main chain. Within each call, it bundles candidates with causal prerequisite ancestors and maximizes a one-step critical-path surrogate against marginal GPU latency. Under causal closure, this surrogate benefit reduces exactly to node-additive terminal probability mass, enabling fast joint batch selection priced by profiled Pre, Core, and Coda CUDA Graph costs. Across five checkpoints from two looped model families, CASS achieves $2.64\times$--$6.48\times$ speedups over full-depth AR on RTX 4090, outperforming the fastest competing method by 4.8%--18.1% across all ten evaluation panels. In controlled comparisons with maximum-width execution, CASS reduces recurrent computation by 37.9%--40.9% while improving throughput across all four model--GPU settings. On RTX A6000, CASS reaches $7.15\times$ speedup over AR on the Main Suite.

## Summary (pipeline, original wording)

_No summary generated._
