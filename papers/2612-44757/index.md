# Efficient Serving of LLM Agents on MoE Models

- Paper: [2612.44757](https://arxiv.org/abs/2612.44757v1)
- Authors: Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz, Kunle Olukotun, Srikant Bharadwaj, Renée St. Amant
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models. However, since prior work addresses agentic workflows and MoE serving optimization separately, serving systems typically handle their bottleneck of expert data movement without exploiting higher-level agentic workflow behavior. We introduce the slice, an abstraction of an LLM request's role in an agentic workflow, and show that each slice prefers to activate its own block of experts. As the serving engine knows the slices of each request before generation, we propose a system that lets the slice rather than the request determine where each token is generated. Slice-aware request dispatch increases expert locality by steering each slice to a dedicated GPU pool. Since the expert working set of each pool is known before its requests arrive, the pool provisions it in advance to exploit the increased locality, both in the case of HBM backed by CPU DRAM and across HBM in a multi-GPU scenario. We implement our system in SGLang, and, under the same time-between-tokens (TBT) budget, it improves the decode throughput by up to 1.40x under expert parallelism, 1.45x with CPU DRAM offloading and 1.39x on single-GPU instances.

## Summary (pipeline, original wording)

_No summary generated._
