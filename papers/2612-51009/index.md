# SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding

- Paper: [2612.51009](https://arxiv.org/abs/2612.51009v1)
- Authors: Rayane Bencharef, Mohamed Cheriet
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Despite the growing capabilities of Vision-Language Models (VLMs) in document understanding, how they internally represent document layout remains poorly understood. We investigate the layer-wise decodability of geometric and logical layout information across all core modules of three VLMs using dense, question-independent linear probing at the individual patch level on DocLayNet and PubLayNet. Our results reveal distinct representational dynamics: geometric components become decodable from early vision encoder layers, whereas most logical components reach peak decodability in intermediate language model layers. Logical components exhibiting consistent visual and spatial patterns constitute notable exceptions to this dichotomy. We further investigate layout signals under visual and spatial perturbations, revealing distinct sensitivities across modules and suggesting different underlying representational cues. As a complementary study, we use sparse autoencoders to investigate whether small sets of latent features can be associated with specific layout signals. Through targeted activation interventions, we identify small sets of latent features whose activations can be modulated to steer layout probe logits toward specific layout classes. Together, these findings provide insights into the internal organization, representational dynamics, and steerability of semantic layout signals in VLMs. They lay the groundwork for further interpretability studies in visual document understanding and could inform the design of more layout-aware architectures and targeted layout-level interventions.

## Summary (pipeline, original wording)

_No summary generated._
