# Physical Gym: Co-designing computation and control for physical systems

- Paper: [2612.44726](https://arxiv.org/abs/2612.44726v1)
- Authors: Kairui Feng, Zihao Yuan, Bin He
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Where should a controller spend its time? We developed Physical Gym, a JAX framework that separates a scoring simulator from the digital twin available to the controller. In five systems we paired operating conditions and varied observations, solver budgets and command timing. In adaptive optics, retaining two earlier measurements improved return by 2.449 points. Increasing solver iterations from 40 to 400 gained 0.074. In rocket landing, keeping feedback active and discarding corrections older than 300 ms reduced failure from 23.83% to 11.38%. In charging, switching from path integral control to 16-iteration predictive control reduced the mean cost of collecting four episodes from 15.92 to 0.15 points. Across 30 methods, 62 of 147 evaluated combinations met their violation limits. The results support securing time-critical feedback first, then comparing the control gains from better estimates and additional solver iterations.

## Summary (pipeline, original wording)

_No summary generated._
