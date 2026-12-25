# Right Rows, Wrong Rule? Testing Text-to-SQL Filters by Recombining Observed Values

- Paper: [2612.41206](https://arxiv.org/abs/2612.41206v1)
- Authors: Zhiyang Niu, Shirong Cai, Weinan Zhang, Shuhan Qi, Jiajia Zhang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A text-to-SQL system can omit a condition from a question and still select exactly the right rows. Detecting the omission requires a record that violates just that condition. We study how a benchmark designer can supply such evidence before seeing any predictions. We form test rows by recombining values observed in each column. For filters that conjoin column intervals, we derive the minimum number of extra rows needed to certify agreement with a reference filter on all recombinations. If any combination qualifies, we need only test the interval boundaries left unchecked by the original table. Otherwise, every untested combination could be the only row a competing filter accepts. The first case covers most WikiSQL questions and requires a median of two additional rows. In this group, our tests expose 348 disagreements among WikiSQL-Transformer predictions that match both the answer and the selected rows. In 80 cases, the filter accepts every qualifying row and some extra rows. Even with the same numbers of positive and negative tests, random sampling would miss nearly nine in ten of these 80 errors on average.

## Summary (pipeline, original wording)

_No summary generated._
