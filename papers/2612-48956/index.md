# Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control

- Paper: [2612.48956](https://arxiv.org/abs/2612.48956v1)
- Authors: Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3735
- Topics: Language Models, Reinforcement Learning, Efficient LLMs, Reasoning & Agents

## Abstract

Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate from a synthetic crafting world, designed for this purpose, in which every move and every action is a single token and any episode can be replayed and verified exactly. A 290M-parameter decoder is pretrained from scratch on two million goal-conditioned episodes constructed by a planner, without exploration, rewards or observations of the world. Prompted with a list of goals, the model completes 19.5% of held-out missions, each comprising about seventeen goals and two thousand tokens, in a single attempt and without violating any rule. Within 64 attempts it solves 99% of them. The position of the agent, which is never given to the model, can be read out linearly from its activations. Fine-tuning with Group Relative Policy Optimization, rewarded by the world's replay checker, raises single-attempt success to 50% (41 to 53% across three pretraining runs), and about half of this gain can also be obtained by continuing pretraining on complete episodes. On a larger pool of goals, fine-tuning improves success on all five independently generated worlds, by 8.9 percentage points on average. It acts mainly by making single attempts more reliable, with no measurable dependence on the form of the reward, whereas imitation of the model's own successes yields a much smaller gain. Missions containing pairs of goals that were withheld from training are solved 40 to 45% less often, a deficit that persists after fine-tuning. The results indicate that the training procedure of language models transfers to the open-loop control of an agent in a known, deterministic world.

## Summary (pipeline, original wording)

- **Problem:** Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language.
- **Method:** We apply it to the behaviour of an agent and ask whether the resulting model can control the agent.
- **Key result:** A 290M-parameter decoder is pretrained from scratch on two million goal-conditioned episodes constructed by a planner, without exploration, rewards or observations of the world.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48956v1
- **Key numbers:**
  - 290 reported value (M) — A 290M-parameter decoder is pretrained from scratch on two million goal-conditioned episodes constructed by a planner, without exploration, rewards or observations of the world. (source: https://arxiv.org/abs/2612.48956v1)
  - 19.5 reported value (%) — Prompted with a list of goals, the model completes 19.5% of held-out missions, each comprising about seventeen goals and two thousand tokens, in a single attempt and without violating any rule. (source: https://arxiv.org/abs/2612.48956v1)
  - 64 reported value — Within 64 attempts it solves 99% of them. (source: https://arxiv.org/abs/2612.48956v1)
  - 99 reported value (%) — Within 64 attempts it solves 99% of them. (source: https://arxiv.org/abs/2612.48956v1)
  - 50 reported value (%) — Fine-tuning with Group Relative Policy Optimization, rewarded by the world's replay checker, raises single-attempt success to 50% (41 to 53% across three pretraining runs), and about half of this gain (source: https://arxiv.org/abs/2612.48956v1)
  - 41 reported value — Fine-tuning with Group Relative Policy Optimization, rewarded by the world's replay checker, raises single-attempt success to 50% (41 to 53% across three pretraining runs), and about half of this gain (source: https://arxiv.org/abs/2612.48956v1)

## Buildability

- Method family: lora
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, control, optimization
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language.; We apply it to the behaviour of an agent and ask whether the resulting model can control the agent.; A 290M-parameter decoder is pretrained from scratch on two million goal-conditioned episodes constructed by a planner, without exploration, rewards or observations of the world.; Fine-tuning with Group Relative Policy Optimization, rewarded by the world's replay checker, raises single-attempt success to 50% (41 to 53% across three pretraining runs), and about half of this gain can also be obtaine; On a larger pool of goals, fine-tuning improves success on all five independently generated worlds, by 8.9 percentage points on average.; It acts mainly by making single attempts more reliable, with no measurable dependence on the form of the reward, whereas imitation of the model's own successes yields a much smaller gain.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
