# SERESA: Selective Recurrence Restriction for State Space Duality Acceleration

- Paper: [2612.39043](https://arxiv.org/abs/2612.39043v1)
- Authors: Byoungchan Ko, Minseok Kang, Keonyoung Lee, Chanyoung Kim, Hyunwoo Kim, Dahuin Jung
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Mamba-2's State Space Duality (SSD) enables hardware-efficient chunk-wise recurrence, yet its computational efficiency does not translate proportionally into prefill latency. Despite accounting for less than 5% of FLOPs, SSD consumes nearly 20% of prefill latency, motivating us to examine temporal dependencies across SSD heads. While SSD applies full recurrence uniformly, recurrent contributions to the SSD output vary substantially in temporal range across heads. We quantify this heterogeneity by defining the effective recurrence distribution and its expected lag, Effective Recurrence Length (ERL). Our ERL analysis reveals that most heads concentrate their contributions at short temporal lags, whereas long-range recurrence is confined to a small subset of heads. The head-wise ERL ordering also remains stable across input distributions, revealing a quasi-static recurrence structure. Building on this, we propose SERESA, a training-free framework that selectively restricts recurrence. SERESA determines the number of restricted heads from the ERL distribution and selects heads that retain the most contribution within a prescribed recurrence length. It reduces their intra- and inter-chunk computation while recovering boundary-crossing contributions through boundary correction, leaving full recurrence for the remaining heads. Without additional training or input-dependent reselection, SERESA restricts 78% to 83% of heads across Mamba-2 and Nemotron-H while closely matching full-recurrence baseline perplexity and downstream accuracy. SERESA achieves SSD core speedups of 1.75$\times$ to 2.02$\times$ and end-to-end prefill speedups of 1.06$\times$ to 1.22$\times$ on its own and up to 1.29$\times$ with projection quantization. Code is available at https://github.com/cau-hai-lab/SERESA.git.

## Summary (pipeline, original wording)

_No summary generated._
