# Sleep Is All You Need

- Paper: [2612.48527](https://arxiv.org/abs/2612.48527v1)
- Authors: Jiacheng Zheng
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A programmer can spend the night repairing a defect that the next model release will fix by morning. We study a finite queue of such defects, a deadline, and a programmer who can resolve one issue per slot. We introduce SLEEPER, a scheduling policy that wakes the programmer when the expected cost of leaving one more issue open exceeds the cost of a patch. The last update precedes scoring. Each unresolved issue incurs a unit penalty. One threshold per slot implements the optimal policy. We prove that sleeping through the entire project is optimal exactly when the probability that an issue survives one release is at most the relative cost of fixing it. At a fixed mean rate of progress, releases that resolve issues together can make waking earlier optimal. On a synthetic benchmark with twelve issues and independent fixes, SLEEPER uses 2.43 human patches, clears the queue in 96.36% of projects, and reduces expected loss by 11.97% relative to the best fixed alarm. Training requires no waking examples.

## Summary (pipeline, original wording)

_No summary generated._
