# Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls

- Paper: [2612.46686](https://arxiv.org/abs/2612.46686v1)
- Authors: Shuyang Xie, Shuxiao Xie, Dezhi Ran, Wei Yang, Tao Xie
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coding agents run tool calls with side effects: deploying services, calling paid APIs, or sending email. When a stop, crash, or timeout interrupts a call, the resumed model initially sees only what the execution harness recorded. Because an interrupted call may finish or keep running unseen, what happened, what the harness knows, and what it reports can diverge. If the harness drops the call or asserts failure without evidence, the model may repeat the action or mislead the user. Judging reports against harness knowledge rather than unobserved outcomes yields one principle: a harness should retain every started call in history and report what it knows, no more and no less. Using HarnessCheck, our automated interruption testbed, we find that 15 coding harnesses (16 versions) violate this principle in 144 of 226 tested scenarios, most often overstating what they know. Code and trace analysis shows that interrupted commands often keep running, yet harnesses discard started calls during recovery or emit generic failure or cancellation errors without checking state. These misleading reports steer real models to repeat actions with side effects or prematurely report missing output. Guided by this principle, a minimal fix preserves call records through recovery and replaces unsupported errors with stop and crash messages that report unknown outcomes and advise checking state. Across five harnesses and five model families, this fix cuts repeats from 203/315 to 11/314.

## Summary (pipeline, original wording)

_No summary generated._
