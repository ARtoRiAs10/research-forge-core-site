# Same Transcript, Different Feedback: How Audio Language Models Correct Learners' Spoken French

- Paper: [2612.48413](https://arxiv.org/abs/2612.48413v1)
- Authors: Yanzhang Wang, Junchi Yao, Yi Xu, Lijie Hu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Audio language models (ALMs) increasingly support language tutoring, yet they can give conflicting feedback even when they faithfully transcribe the same learner error. We introduce ParleFix, a spoken French benchmark comprising 476 learner recordings and 1,100 synthetic recordings across six error categories. Evaluating seven ALMs across two interaction formats, we uncover a discrepancy between conventional evaluation metrics and successful correction. All seven models improve their reference edit matching rates under joint processing, yet two repair fewer sentences. To explain this discrepancy, we propose Verdict-Span-Replacement (VSR), a framework that decomposes corrective feedback into error detection, span selection, and replacement generation. Our causal interventions reveal that increasing a model's tendency to report errors does not necessarily improve correction, whereas expanding the selected span increases repair success by a factor of 3.4 on a targeted set of failed edits. Building on these insights, we develop ReEdit, a selective revision strategy that improves sentence repair without increasing false alarms in our controlled evaluation. Our findings provide a framework for diagnosing and improving the reliability of ALMs in language tutoring.

## Summary (pipeline, original wording)

_No summary generated._
