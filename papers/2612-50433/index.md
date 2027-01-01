# Many Heads, One Pass: When Are Calibrated LLM Probes Worth Their Cost?

- Paper: [2612.50433](https://arxiv.org/abs/2612.50433v1)
- Authors: Vivek Singh, Weijia Chen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Many applications need several classification decisions about the same input. One natural approach is to run a frozen large language model (LLM) once and train a small classifier on its hidden states for each decision. It is unclear when this is worth the cost of running the LLM. We study banks of calibrated linear probes, mainly on text, with small stress tests on images and video. We ask how accurate they are, how many labels they need and what they cost to run. How much a shared pass saves depends on whose quality must be protected. In exploratory experiments, stopping every probe at one shared layer cut estimated inference time by 38-48% when the average validation area under the ROC curve (AUROC) was allowed to drop by at most 0.005. When every probe had to stay within that limit, the saving was only 0-16%. With 48 labelled records per probe, always using the same full-depth representation gave a higher average AUROC than our rule for choosing the layer and pooling on all three benchmarks we tested. This holds for samples that could be split for training, selection and calibration, and leaves out labels with too few usable samples. The fixed probe did not consistently beat zero-shot prompting. With full supervision, fine-tuned encoders reached a similar observed AUROC on two multi-label benchmarks at a much lower inference cost.

## Summary (pipeline, original wording)

_No summary generated._
