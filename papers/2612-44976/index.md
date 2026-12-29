# REFRAIN: Recognition-Guided Supervision Curation from Diverse Speech Enhancement Teachers

- Paper: [2612.44976](https://arxiv.org/abs/2612.44976v1)
- Authors: Xinbei Li, Yumiao Li, Yaoyuan Yan, Yue Qu, Haoyang Han, Yichen Bao, Haoxiang Jie
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quality-oriented speech enhancement (SE) may improve perceptual quality while degrading automatic speech recognition (ASR). In narrowband (8 kHz) telephone applications, paired clean references are often unavailable and transcription supervision is limited. We propose REFRAIN (Recognition-First Ranking and Integration), a streaming SE method that separates the acquisition of diverse enhancement behaviours from recognition-guided supervision curation. A pretrained general-purpose teacher, three objective-specific teachers independently fine-tuned with different reference-free quality rewards and a learned near-identity teacher provide candidate behaviours. For each transcribed training utterance, we select the teacher with the lowest Qwen3-ASR error, using quality scores to break ties. We exclude utterances for which all teachers perform worse than the unprocessed input. A single streaming student learns the selected behaviours through on-policy velocity distillation. Inference requires neither ASR nor teacher selection. On real-world Mandarin telephone speech, REFRAIN yields lower corpus-level tone-free Pinyin initial-final error rate (micro-PER) estimates than the input and all five teachers on the development and test sets under Qwen3-ASR, which also guides checkpoint selection. This holds for both full-utterance and streaming enhancement. With full-utterance enhancement, all six reported external recognisers yield lower test micro-PER and all four reference-free quality scores improve on both sets.

## Summary (pipeline, original wording)

_No summary generated._
