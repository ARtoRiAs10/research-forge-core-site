# What Do MRI Pixels Add to Vestibular Schwannoma Growth Prediction? Paired Tests of Image Content and Growth Labels

- Paper: [2612.37247](https://arxiv.org/abs/2612.37247v1)
- Authors: May Mei
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A convolutional network can alter a growth forecast with blank inputs. What does MRI add? Given released vestibular schwannoma masks, we fitted separate models for UCSD (115 pretreatment intervals, 63 patients) and MC-RC2 (82 surveillance intervals, 36 patients). Earlier five-fold image model evaluations covered all 99 patients and 73 others later reserved for validation or testing and excluded here. For each growth definition we froze its geometry model, paired four corrections across 20 seeds and scored each fit under all four definitions. Blank crops preserved in-plane boundaries but lost slice count after pooling. Folds covering 54 of 99 patients selected zero updates under shared tuning. Gain was comparator minus MRI Brier loss in thousandths. For interval and annualized growth above 20%, respectively, gains over blanks were +0.002 and +0.149 in UCSD and -0.933 and +0.779 in MC-RC2. Gains over geometry were -0.541, +0.019, -0.944 and +0.821 in the same order. All eight conditional 95% intervals included zero. In an exploratory UCSD subset of 12 patients, second contours changed six of 26 interval labels at 20%. Reducing follow-up volume by 5% changed four. Under shared tuning, the same three flips in one fold accounted for both changes in gain over blanks. Neither cohort established a consistent benefit from restoring the MRI crop under this protocol.

## Summary (pipeline, original wording)

_No summary generated._
