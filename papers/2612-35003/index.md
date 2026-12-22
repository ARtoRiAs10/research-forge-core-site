# SEAR-VLM: Semantic Embedding for Any Region Learned with Structured MLLM Annotations

- Paper: [2612.35003](https://arxiv.org/abs/2612.35003v1)
- Authors: Klara Janouskova, Zuzana Moravcikova, Nikita Kisel, Jiri Matas
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce SEAR-VLM, which turns a pretrained vision-language model (VLM) into a region encoder by conditioning its pooling head on the query region. Each image is encoded once, after which the supplied boxes or masks restrict pooling attention over its cached patch tokens to produce embeddings in the pretrained image-text space. To supply its supervision, we introduce STructured Region Annotations single Pass (STRAP) dataset. A single pass of an open-weight multimodal large language model (MLLM) returns a machine-readable record that jointly localizes and describes the objects in each image, avoiding multi-stage annotation pipelines. We annotate 2M web images with no human labels. When finetuning only the pooling head, SEAR-SigLIP2 improves over the frozen SigLIP2 readout on five fine-grained benchmarks by 15.2 percentage points on average and by 11.8 percentage points on seven open-vocabulary region-recognition benchmarks. We also apply SEAR-VLM to DINOv3 and CLIP, outperforming all evaluated region embedding methods.

## Summary (pipeline, original wording)

_No summary generated._
