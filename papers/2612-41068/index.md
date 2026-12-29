# Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- Paper: [2612.41068](https://arxiv.org/abs/2612.41068v1)
- Authors: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3657
- Topics: Language Models, Multimodal, Efficient LLMs, Computer Vision

## Abstract

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit when predicted from text. We therefore learn a compact channel bottleneck to trade minimal oracle fidelity for much stronger predictability. Within this space, teacher forcing trains on reference histories, whereas inference relies on sampled predictions. Perturbing training histories narrows this gap, but fixed reference targets may conflict with valid choices in the altered history. We therefore introduce History-Adaptive Supervision (HAS), which shifts the next-group target by the preceding group's feature residual, preserving the local reference increment. We further introduce Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and post-train the predictor with rewards on synthesized videos. With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models.

## Summary (pipeline, original wording)

- **Problem:** Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified.
- **Method:** We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer.
- **Key result:** With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41068v1
- **Key numbers:**
  - 5 reported value (B) — With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. (source: https://arxiv.org/abs/2612.41068v1)
  - 82.83 reported value — With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. (source: https://arxiv.org/abs/2612.41068v1)
  - 27.93 reported value — With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. (source: https://arxiv.org/abs/2612.41068v1)
  - 3.26 reported value — It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models. (source: https://arxiv.org/abs/2612.41068v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer.; We therefore learn a compact channel bottleneck to trade minimal oracle fidelity for much stronger predictability.; We therefore introduce History-Adaptive Supervision (HAS), which shifts the next-group target by the preceding group's feature residual, preserving the local reference increment.; We further introduce Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and post-train the predictor with rewards on synthesized videos.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
