# Speculative Decoding Already Knows Where Your Model Is Unsure

- Paper: [2612.35041](https://arxiv.org/abs/2612.35041v1)
- Authors: Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Language-model agents act on the outputs they generate, but detecting a wrong output before it is acted on remains challenging. Existing uncertainty estimators either read only the generating model's own scores or run a second model over every answer, adding inference cost. To address this, we show that speculative decoding already computes such a second opinion: for every token, whether a cheap drafter agreed with the target model, a result that serving systems currently discard. We study 4 targets from 8B to 32B parameters, 21 drafter configurations and six tasks spanning question answering, mathematics and BFCL tool calls. An offline estimator reproduces live vLLM acceptance token for token, at 0.996 or higher for 10 of the 11 drafters on the 8B targets. On tool calls, a small same-family drafter adds a significant +0.017 to +0.019 AUROC over every free score of Qwen3-8B under both labels, and a second small model's own surprisal adds about +0.026 from either family. On question answering and mathematics, acceptance changes AUROC by at most +/-0.005 in 80% of cells. Cross-family drafters and a 32B target show why: acceptance tracks the target's token entropy, so the tokens that are hard for the target are hard for any small model. The greedy outcome itself is logged at no cost.

## Summary (pipeline, original wording)

_No summary generated._
