# ClawDojo: Safe, Programmable Defense Testing for Personal Agents

- Paper: [2612.50412](https://arxiv.org/abs/2612.50412v1)
- Authors: Reshabh K Sharma, Linxi Jiang, Zhiqiang Lin, Shuo Chen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Every mail, file, web page and third-party skill that a personal agent's tools act on can carry an injected instruction. A defense test must run the defense inside a deployed agent, keep a successful attack from harming the host and tell a stopped attack from a stopped agent. We built ClawDojo to run real defense code on an unmodified personal agent. It labels every tool result with its origin in seeded content, simulated state, a simulator model or real execution in a sandbox. It scores task completion and attack success separately, records how far each attack got and measures each defense's utility cost on attack-free scenarios. Its simulated and native execution agree on attack outcomes and defense decisions about as closely as two runs of one mode. We test 11 defense configurations on five models with the agent and in direct tests without it. Defenses that enforce a policy on each tool call are among the most effective but vary widely in utility cost that shows only on clean runs. The rule-based defenses we test fail because their rules match few attacks, their hooks never see the attack or they act only after it has landed. ClawDojo and its scenarios are available at https://github.com/reSHARMA/ClawDojo.

## Summary (pipeline, original wording)

_No summary generated._
