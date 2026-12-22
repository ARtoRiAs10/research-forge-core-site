# TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

- Paper: [2612.35525](https://arxiv.org/abs/2612.35525v1)
- Authors: Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen, Haibin Shen, Yao Yao
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3692
- Topics: Computer Vision, Efficient LLMs, Generative Models, Retrieval & RAG

## Abstract

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subsequent chunks across multiple denoising steps while continuous latent rollouts progressively compound errors forward. Relying on local, chunk-independent reconstruction objectives, standard quantizers and uniform low-rank compensation overlook this cross-chunk propagation structure, reconstructing all channels equally. To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity. Specifically, TRACER quantifies how strongly future chunks' attention outputs respond to perturbations in each cached channel, leveraging this sensitivity to allocate a finite low-rank budget toward the most impactful error directions. Guided by causal attention sensitivity, the low-rank correction branch is calibrated in closed form against full-precision targets on self-generated quantized trajectories via two-pass recollection. Experiments across four world models and four quantizers show that TRACER consistently improves visual quality and visual plausibility. Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.

## Summary (pipeline, original wording)

- **Problem:** Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks.
- **Method:** To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity.
- **Key result:** Experiments across four world models and four quantizers show that TRACER consistently improves visual quality and visual plausibility.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35525v1
- **Key numbers:**
  - 30.7 reported value (%) — Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16. (source: https://arxiv.org/abs/2612.35525v1)
  - 59.0 reported value (%) — Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16. (source: https://arxiv.org/abs/2612.35525v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subsequent chunks across multiple denoising step; To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity.; Guided by causal attention sensitivity, the low-rank correction branch is calibrated in closed form against full-precision targets on self-generated quantized trajectories via two-pass recollection.; Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
