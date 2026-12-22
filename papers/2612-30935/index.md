# EMDiT: A Multimodal Diffusion Transformer for Unified EEG Decoding

- Paper: [2612.30935](https://arxiv.org/abs/2612.30935v1)
- Authors: Weihao Li, Jiaxin Qi, Shaofeng Zhang, Xinting Hu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3493
- Topics: Multimodal, Computer Vision, Generative Models, Reinforcement Learning

## Abstract

A fundamental challenge in EEG-based brain-computer interfaces (BCIs) is to model the relationships among stimulus-evoked neural responses, perceived visual content, and natural language. However, existing frameworks typically treat EEG image reconstruction and EEG captioning as separate tasks, training task-specific models independently and leaving shared image-text semantics underexploited. To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone. Specifically, EMDiT first learns an image-text-aligned EEG representation via contrastive learning, and then projects the aligned EEG, image, and text features as separate token streams into a joint image-text space in a multi-stream MM-DiT. Modeled through cross-modal attention and mask-conditioned generation, this shared space enables text supervision to enforce semantic fidelity in image reconstruction and visual features to enrich EEG captions with fine-grained details. Experiments on THINGS-EEG show that a single EMDiT model achieves state-of-the-art performance on both tasks, surpassing dedicated single-task models. Controlled ablations further confirm that coupling visual features with textual features in this joint space mutually boosts both tasks over single-modality decoding without extra recordings. Our code is available at https://github.com/L-23-git/EMDiT.

## Summary (pipeline, original wording)

- **Problem:** A fundamental challenge in EEG-based brain-computer interfaces (BCIs) is to model the relationships among stimulus-evoked neural responses, perceived visual content, and natural language.
- **Method:** To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone.
- **Key result:** Experiments on THINGS-EEG show that a single EMDiT model achieves state-of-the-art performance on both tasks, surpassing dedicated single-task models.
- **Claimed novelty:** Specifically, EMDiT first learns an image-text-aligned EEG representation via contrastive learning, and then projects the aligned EEG, image, and text features as separate token streams into a joint image-text space in a multi-stream MM-DiT.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, existing frameworks typically treat EEG image reconstruction and EEG captioning as separate tasks, training task-specific models independently and leaving shared image-text semantics underexploited.; To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30935v1
- **Key numbers:**
  - 23 reported value — Our code is available at https://github.com/L-23-git/EMDiT. (source: https://arxiv.org/abs/2612.30935v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this limitation, we propose EMDiT, a unified conditional-generation framework that jointly models both tasks within one backbone.; Specifically, EMDiT first learns an image-text-aligned EEG representation via contrastive learning, and then projects the aligned EEG, image, and text features as separate token streams into a joint image-text space in a
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
