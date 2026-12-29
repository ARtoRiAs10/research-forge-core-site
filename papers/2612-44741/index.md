# Which Layers of Multimodal LLMs Are Effective for Anomaly Detection? A Layer-wise Analysis across Images and Videos

- Paper: [2612.44741](https://arxiv.org/abs/2612.44741v1)
- Authors: Satoshi Hashimoto
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this paper, we comprehensively evaluate layer-wise features of multimodal large language models (MLLMs), from the vision encoder through the LLM, and clarify which layers are effective for anomaly detection. An MLLM connects vision-encoder features to the LLM through a projector, and downstream tasks commonly use final-layer features. However, while deep features carry high-level semantics and alignment with text, shallow and intermediate layers retain information relevant to vision-centric tasks, such as local appearance and fine-grained shape. We therefore extract features from each layer of the vision encoder, the projector, and the LLM of up to six MLLMs, and compare layer-wise performance. On three image anomaly detection datasets, we consider only the one-class setting and evaluate image-level kNN and PatchCore, which uses patch-level distances. On six video anomaly detection datasets, we use the WVAD, UVAD, and FSVAD (weakly supervised, unsupervised, and fully supervised video anomaly detection) settings, depending on the dataset. We find that intermediate layers of the vision encoder are effective for appearance anomalies, whereas LLM layers are effective for video anomalies. On MVTec AD and VisA, when PatchCore is used, the best layer of the vision encoder is an intermediate layer for every model. In contrast, in video anomaly detection, an LLM layer is the best in 37 of the 40 combinations of dataset, supervision setting, and model, and a layer in the latter half of the LLM is the best in 33. For the logical anomalies of MVTec LOCO AD, with image-level kNN, the best layer of the vision encoder lies in the latter half for all six models.

## Summary (pipeline, original wording)

_No summary generated._
