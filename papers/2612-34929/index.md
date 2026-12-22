# UniBraD: A Unified Multimodal Multitask Framework for Non-invasive Brain Decoding

- Paper: [2612.34929](https://arxiv.org/abs/2612.34929v1)
- Authors: Yulin Zhou, Jintao Guo, Shumeng Li, Luyang Cao, Jian Zhang, Jingyu Zhou, Liwen Wan, Hairong Zheng, Yinghuan Shi
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent progress in vision--language and generative models has substantially accelerated the development of non-invasive brain decoding. However, existing studies typically investigate hemodynamic signals measured by fMRI, EEG and MEG in isolation, leaving unified decoding across these fundamentally different neural modalities largely underexplored. Meanwhile, most multimodal approaches remain task-specific, relying on separate architectures, and optimization objectives for individual decoding tasks. Extending such systems to new output formats consequently requires substantial model redesign and retraining, limiting their scalability beyond a predefined set of tasks. General-purpose models for natural-image understanding and generation offer a promising solution by formulating heterogeneous decoding objectives within a unified framework, thereby supporting applications, such as stylized generation. To this end, we introduce UniBraD, a unified multimodal multitask framework for decoding fMRI, EEG, and MEG signals. To support unified training and evaluation, we further construct Neuro2K, which harmonizes public fMRI, EEG, and MEG recordings at the visual-concept level, covering 2,341 unique concepts from approximately 1,036.2 recording hours. UniBraD maps heterogeneous neural observations into shared brain tokens and decodes them with a general-purpose generative backbone. Conditioned on task instructions, the unified model supports brain-to-image retrieval, brain-to-text caption generation, brain-to-image reconstruction, and brain-guided image editing. Experiments on three public datasets, THINGS-fMRI, THINGS-EEG2, and THINGS-MEG, demonstrate that UniBraD consistently outperforms both modality-specific and unified baselines across neural modalities and decoding tasks by 14.25% in semantic retrieval. The code is available at https://github.com/Yulia-lin/UniBraD .

## Summary (pipeline, original wording)

_No summary generated._
