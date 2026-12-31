# Selective Answer Replacement in Frozen Language Models

- Paper: [2612.48651](https://arxiv.org/abs/2612.48651v1)
- Authors: Jubba Smail, Massa Baali
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Language models can produce plausible but incorrect responses even when another generation from the same frozen model answers correctly. Recovering these alternatives could improve reliability at inference time, but replacement can also discard an answer that was already correct. We study this trade-off in selective answer replacement (SAR): a greedy response is paired with one independent sample, which replaces it only when an external verifier assigns a sufficiently higher score. Prospective ARC-Challenge and CommonsenseQA evaluations with Jev improve strict final-choice accuracy by 2.05-5.02 percentage points across Granite 1B and 3B, with significant gains in all four comparisons. A common prospective GSM8K protocol yields numeric-answer gains of 1.74-6.90 percentage points across Granite, Phi and Qwen, significant on all three models. Separating available corrections, recovered errors and harmful replacements shows how a weaker standalone sample can still supply useful answers. Jev, Clef and an OpenAI decision model also each improve on greedy when scoring identical saved responses. Requiring a larger score advantage before replacing an answer prevents some harmful changes but also misses useful corrections. Choosing this requirement on separate development questions did not establish a better balance of these errors than always choosing the higher-scored answer, under the tested weighting of errors. Grading requirements can change which policy is preferred. On the measured deployment cohort, median warm serial latency is approximately three times greedy latency; voting or a larger model offers a better observed accuracy-latency trade-off in some comparisons. In this two-candidate setting, gains over greedy do not by themselves establish the value of a retention margin or a preferred deployment policy.

## Summary (pipeline, original wording)

_No summary generated._
