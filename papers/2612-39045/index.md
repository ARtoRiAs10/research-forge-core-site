# Difficulty Is Not Capability: A Systematic Study of Specialist-VLM Fusion under Accuracy-Cost Constraints

- Paper: [2612.39045](https://arxiv.org/abs/2612.39045v1)
- Authors: Vlad-Cristian Miclea, Anca Chetan, Paul Pop, Patric Fulop, Sergiu Nedevschi
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Combining specialised perceptual models with generative vision-language models (VLMs) can exploit complementary visual capabilities. However, difficulty for one model does not necessarily indicate that another can provide a useful or cost-effective alternative. We analyse heterogeneous fusion through a common correction-breakage framework that separates complementary competence, harmful overrides and inference cost. This framework guides a systematic study of four connected decisions: when to fuse, what information to transfer, how to decompose the task, and how much reasoning to allocate. Our evaluation spans six visual capability types and five VLMs, using strong inexpensive references, paired comparisons, held-out operating points and measured costs. In recognition, confidence-based deferral rarely outperforms fusion with a second encoder. Substantial gains are nevertheless possible when the VLM combines high conditional competence with low breakage, albeit at considerably higher cost. Transferring specialist information improves fusion primarily by suppressing harmful overrides rather than increasing correction, with benefits that depend on the model and task. Role decomposition is particularly effective when semantic interpretation and perceptual execution require complementary capabilities, gaining 24-34 gIoU points over the re-ranked specialist pipeline in reasoning segmentation when the VLM rewrites the query from the image or localises the target itself. Additional reasoning can substantially improve compositional verification, but its benefits vary across models and visual capabilities. These findings show that complementary capabilities alone do not guarantee effective fusion. Their utility depends on how models are selected, informed, assigned roles and allocated computation. We derive empirically grounded design guidelines and release reproducible evaluation outputs.

## Summary (pipeline, original wording)

_No summary generated._
