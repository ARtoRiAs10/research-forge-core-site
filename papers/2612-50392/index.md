# Forget Not the "Not": Tracing and Boosting Negation in Unified Multimodal Models

- Paper: [2612.50392](https://arxiv.org/abs/2612.50392v1)
- Authors: Jiyoon Kim, Junha Park, Jaehui Hwang, Songkuk Kim, Jong-Seok Lee
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Unified multimodal models (UMMs) generate images with a large language model, yet they still ignore negation: asked for "a woman without sunglasses," they often draw the sunglasses. We analyze why UMMs fail on negation by tracing the negation cue (not, no, without) through their language backbone. To this end, we introduce a contribution score that traces an MLP neuron back to the value vector of each prompt token, and apply it to three UMMs, LANCE-3B, Show-o2-7B, and Ovis-U1-3B. Negation turns out to be stored in a small set of MLP neurons at the sentence embedding token: only 14 of about 400K neurons (0.004%) in LANCE-3B. Moreover, a single early-layer neuron reads the negation cue directly, ranking it first among all prompt tokens in 96-100% of negated prompts. Yet this negation signal fades in later layers, so we ask whether strengthening the negation cue helps deliver the negation to the generated image: amplifying the negation cue's value vector at a single layer, without any training, improves negation success in all three UMMs. Negation in UMMs is read, but not delivered strongly enough to the generator.

## Summary (pipeline, original wording)

_No summary generated._
