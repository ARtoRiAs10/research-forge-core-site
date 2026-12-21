# jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities

- Paper: [2612.31221](https://arxiv.org/abs/2612.31221v1)
- Authors: Florian Hönicke, Saba Sturua, Quentin Herreros, Michael Günther, Andreas Koukounas, Georgios Mastrapas, Mohammad Kalim Akram, Maximilian Werk, Han Xiao
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce jina-embeddings-v5.1-omni-nano (0.95B parameters) and jina-embeddings-v5.1-omni-small (1.56B), two omni-modal embedding models for text, image, documents, video and audio. We evaluate both models on five benchmarks spanning text, image, audio, video and mixed modalities (MTEB Multilingual v2, MIEB, MAEB, MVEB and MMEB-V3). We extend jina-embeddings-v5-omni through staged continued training while mitigating forgetting of existing capabilities. Whereas v5-omni trains only modality projectors, we further train the projectors, introduce LoRA adapters into the vision and audio encoders, and adapt the text task LoRAs. Document-selective self-distillation preserves visual document retrieval, and supervised and label-anchored contrastive losses improve classification. We also expand the scale and diversity of the multimodal training data. Relative to v5-omni, the five-benchmark mean increases by 5.3 points on jina-embeddings-v5.1-omni-nano and 3.3 points on jina-embeddings-v5.1-omni-small, led by video (+12.0 and +8.4), while multilingual text and visual document retrieval performance are maintained. Merging the task adapters retains the exact model architecture of v5-omni, and the embeddings support Matryoshka truncation and low-bit quantization.

## Summary (pipeline, original wording)

_No summary generated._
