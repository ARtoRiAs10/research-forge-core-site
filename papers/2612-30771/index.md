# When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization

- Paper: [2612.30771](https://arxiv.org/abs/2612.30771v1)
- Authors: Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti, Muhammad Fadhil Amri, Ganjar Widiatmansyah, Evan Purnama
- Published: 2026-12-18 · Venue: 2026 13th International Conference on Advanced Informatics: Concepts, Theory and Applications (ICAICTA), Kampar, Malaysia, 2026, pp. 1-6
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3297
- Topics: Language Models, Evaluation & Benchmarks, Computer Vision, Theory

## Abstract

Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks. However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined. We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes. First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness. Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration. Our analysis reveals that the benefit of contrastive learning over standard finetuning is resource dependent: it emerges robustly only under sufficient data and training duration, where contrastive learning trades lexical overlap for semantic quality gains. The architectural extension reveals that the decoder only student exhibits differential sensitivity to contrastive objectives, margin variants achieve competitive performance on coherence, BERTScore, and consistency but do not yield the same broad improvements observed in the encoder-decoder model.

## Summary (pipeline, original wording)

- **Problem:** However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined.
- **Method:** However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined.
- **Key result:** Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration.
- **Claimed novelty:** First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30771v1
- **Key numbers:**
  - 0.5 reported value (B) — Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration. (source: https://arxiv.org/abs/2612.30771v1)

## Buildability

- Method family: distillation
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes.; First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness.; Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
