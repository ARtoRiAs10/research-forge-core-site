# Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges

- Paper: [2612.49023](https://arxiv.org/abs/2612.49023v1)
- Authors: Zhuangzi Li, Shilv Cai, Haihong Xiao, Zhiyi Pan, Jian Jin, Weisi Lin
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-language models increasingly judge image quality, yet the image rarely comes alone: prompts, captions and text inside the picture come with it. We show that this text largely decides the score. On five open judges, one line of negative description lowers the score of the same image by 1.3 to 2.0 points on a 1-5 scale, a caption printed into the picture works just as well, and a quality description that a person wrote for another image lowers agreement with human opinion by 0.25 to 0.47 SRCC. Yet the judges see the defects the text denies: they answer yes/no questions about them correctly 89-100% of the time, and then follow the text. Training the judge to ignore the text removes the bias but makes it deaf: it can no longer tell whether a claim is true. We propose consistency self-distillation (CSD), in which the judge's own text-free perception serves both as the score target and as the label for verifying the text, so no human labels are needed; for text rendered into the image, its teacher works in pixel space. On two judges, the method removes clear bias on a benchmark of real human text while preserving verification and still using the prompt when judging alignment, consistently across three training seeds, and it lowers no-text SRCC on five public IQA sets by at most 0.01; a third judge from another family loses most of the bias but verifies less reliably. Used as a reward, it narrows but does not close the text channel.

## Summary (pipeline, original wording)

_No summary generated._
