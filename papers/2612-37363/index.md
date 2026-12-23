# Info-Store: Multimodal Information Stores for Long Context Compression

- Paper: [2612.37363](https://arxiv.org/abs/2612.37363v1)
- Authors: Anastasios Tsetsilas, Soroush Seifi, Rahaf Aljundi
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Long multimodal context compression enables the reuse of compact multimodal document representations across multiple queries, avoiding repeated full-context processing. However, existing methods, including trainable memories, often suffer substantial performance degradation compared to full-context processing. We propose info-store, a framework that decouples document knowledge retention from extraction. Document-specific soft-prompt memories are distilled through question-free self-study to preserve information independently of anticipated queries, while a lightweight adapter, pretrained once per domain on proxy data, provides question-answering capabilities, format compliance, and memory composition. We first evaluate info-store on text-only benchmarks, then show its effectiveness on multimodal documents containing text, charts, tables, and images. Across textual and multimodal benchmarks and three models, info-store outperforms training-free and training-based compression methods at compression rates up to ~40x. For documents exceeding the model's context window, info-store maintains robust performance and widens its advantage over competing methods. Our results demonstrate the potential of decoupling information retention from extraction for effective and generalizable multimodal long-context compression.

## Summary (pipeline, original wording)

_No summary generated._
