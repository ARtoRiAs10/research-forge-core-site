# FlipBack: Self-Cued Back-and-Forth Reading for Long-Context Understanding

- Paper: [2612.46736](https://arxiv.org/abs/2612.46736v1)
- Authors: Heng Wang, Kartik Balasubramaniam, Sambit Sahu, William M. Campbell, Yue Wu, Jiawei Han, Heng Ji
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models (LLMs) lose accuracy as their input grows, largely because they fail to locate the few passages holding the evidence, which the question rarely points to. Skilled readers instead read back and forth: they work out what they still need and flip back to reread it. We show that LLMs can do the same. When a Qwen3 model states in a short line what it still needs, the attention of its retrieval heads while it writes that line finds the evidence about twice as often as its attention from the question. We propose FlipBack, a training-free method in which the model repeatedly states what it still needs and rereads verbatim the passages its attention links to it. On six long-context benchmarks, FlipBack raises average accuracy of Qwen3-4B and Qwen3-8B by 40% and 43% over the vanilla model and by more than 12 points over the strongest training-free baseline, at 1.67 $\times$ the model time of direct answering. It also helps Gemma 4 12B with self-selected heads. Ablations show that the gains come from rereading the passages the statement points to, guided by the model's evolving need. The gains are consistent across length, holding at every context length up to 128K tokens.

## Summary (pipeline, original wording)

_No summary generated._
