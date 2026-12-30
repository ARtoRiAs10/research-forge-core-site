# Does Difficulty Survive Rewording? Formulation Sensitivity of LLM Difficulty Representations

- Paper: [2612.46852](https://arxiv.org/abs/2612.46852v1)
- Authors: Riccardo Lunardi, Stefano Civelli, Kevin Roitero, Gianluca Demartini
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models (LLMs) have been shown to encode information about the difficulty of the problems they process. However, it remains unclear whether these representations capture the difficulty of the underlying problem or are sensitive to how that problem is formulated. In this work, we investigate the robustness of difficulty representations in LLMs under meaning-preserving paraphrases. Using 3,975 mathematical questions from the AMC subset of the Easy2Hard benchmark, we generate ten paraphrases per problem and train linear probes on layer-wise representations from eight instruction-tuned LLMs to predict ground-truth difficulty. We evaluate probe generalization across original and paraphrased formulations of the same problems. Our results show that difficulty remains decodable across formulations but is not formulation-invariant, despite the underlying problem remaining unchanged. We further investigate this sensitivity through semantic and lexical similarity, accuracy, and controlled benchmark exposure through fine-tuning. These findings imply that difficulty estimates derived from canonical benchmark wording may not carry over to differently worded requests, so difficulty-aware evaluation should be tested across formulations.

## Summary (pipeline, original wording)

_No summary generated._
