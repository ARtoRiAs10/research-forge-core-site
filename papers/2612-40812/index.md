# Baseline Selection and Scoring Rules Affect Measured Gains in Spatial Crop Evaluation

- Paper: [2612.40812](https://arxiv.org/abs/2612.40812v1)
- Authors: Xizhe Zhang, Fan Shi, Mianzhao Wang, Jiangpeng Zheng, Xu Cheng, Shengyong Chen
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A visual crop can raise multiple-choice accuracy substantially while yielding a much smaller gain in exact directional accuracy, and even its sign can shift when the baseline changes. On 996 ViewSpatial-Bench camera-orientation items (exploratory), cropping gave Qwen2.5-VL-7B-Instruct 49 more multiple-choice hits than a marked full-image retry yet only 11 more exact direction matches; across all 1,838 two-task items, it achieved a net gain of 61 answers over retrying with no clear advantage over keeping its initial answer. We audit how baselines and scoring rules shape measured crop gains across full 1,838-item panels for Qwen3.5-Flash and Qwen2.5-VL-7B-Instruct and 567 paired second-pass items for DeepSeek-V4.1-Flash, forking one option-free first pass into parallel retry and crop arms. Holding predicted directions fixed, we derive a closed-form contrast for excluding adjacent distractors. On a shared 208-item panel selected using historical DeepSeek outcomes and answer choices, DeepSeek and Qwen2.5-VL-7B tied on exact retry accuracy (26 matches each), yet excluding adjacent distractors compressed DeepSeek's gain, amplified 7B's exploratory gain, and left the contrast near zero for Qwen3.5-Flash, while tie order, parser fallbacks, and coordinate interpretation further shifted conclusions. These findings motivate reporting gains over the initial answer alongside angular errors and distractor, tie-breaking, and validity audits.

## Summary (pipeline, original wording)

_No summary generated._
