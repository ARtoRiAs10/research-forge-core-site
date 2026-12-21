# A VLM and SAM 3 Pipeline for the VistaQA Zero-Shot Grounding Challenge

- Paper: [2612.31126](https://arxiv.org/abs/2612.31126v1)
- Authors: Beomjin Ahn
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

VistaQA asks a vision-language system to answer a free-form question and to segment the pixels that support the answer. Its GROVE metric takes the per-sample geometric mean of answer correctness and mask quality, so that neither can compensate for the other. We describe our system submitted to the VistaQA Zero-Shot Grounding Challenge at the VLM4RWD workshop. A single reasoning call to Gemini 4 Argon checks the question's premise, answers, and boxes the evidence its answer refers to. SAM 3 turns the boxes into instance masks, and a failed premise returns an empty mask set. On the 1,157 VistaQA samples the system reaches a GROVE score of 80.61 at epsilon = 0.1, against 45.53 for the strongest published baseline, and leads at all three floors used by the benchmark.

## Summary (pipeline, original wording)

_No summary generated._
