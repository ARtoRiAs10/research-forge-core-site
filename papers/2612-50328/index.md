# EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers

- Paper: [2612.50328](https://arxiv.org/abs/2612.50328v1)
- Authors: Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

While small LLMs in the range of 100M-500M parameters have enabled on-device inference using edge GPUs, mobile SoCs, and even Pi-class systems, bare-metal microcontroller-based deployment remains open to this day for all models beyond a trivial size. The challenges include up to 1-2 MB of on-chip SRAM, no external DRAM, single in-order cores, low-power budgets of 10-100 mW, and an autoregressive loop causing a large KV cache and full vocabulary LM-head matmul every step. Deployments of LLMs on MCUs have been published so far only for synthetic children's stories trained with sub-15M-parameter models. In this paper we introduce three specific areas of research leading to deployment of models like Gemma 3 (270M) onto Cortex-M55-class commodity chips. The ideas proposed in this paper cover a ternary GEMM kernel with entropy-encoded weight transport, KV-aware memory management of SRAM/HyperRAM/Flash, and the graph manipulations required in ExecuTorch to put the pieces together.

## Summary (pipeline, original wording)

_No summary generated._
