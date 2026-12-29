# Showing the Reasoning Hinders Correction: What a Language Model Should See When It Retries

- Paper: [2612.44839](https://arxiv.org/abs/2612.44839v1)
- Authors: Yiderigun Borjigin, Christian J. Cyron, Roland Aydin
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3691
- Topics: Language Models, Reasoning & Agents

## Abstract

Language models are often asked to try again after a verifier judges their first attempt incorrect. A reasoning model's attempt has two parts: the reasoning and the final response that gives the answer. Should the retry see the reasoning? It could help the retry find the mistake, or pull it back to the wrong answer. We vary only what the retry prompt shows, using open-weight models on math, multiple-choice and logic problems. Reasoning models fix 27% of wrong attempts when shown the final response and a note that the attempt was judged incorrect. Adding the reasoning lowers this share to 8%. Reasoning for another problem lowers it as much, while unrelated text of the same length lowers it less. The reasoning also hinders correction across up to three retries and, for three of five models, when kept in the chat history. It does help when a correct attempt is wrongly judged incorrect: retries keep the correct answer 90% of the time, against 82% with the final response and 65% with only the answer. With the real verifiers we test, most rejections are right, so lost fixes outweigh this gain. Retry prompts built from the attempt should not show the reasoning.

## Summary (pipeline, original wording)

- **Problem:** We vary only what the retry prompt shows, using open-weight models on math, multiple-choice and logic problems.
- **Method:** A reasoning model's attempt has two parts: the reasoning and the final response that gives the answer.
- **Key result:** Reasoning models fix 27% of wrong attempts when shown the final response and a note that the attempt was judged incorrect.
- **Claimed novelty:** Language models are often asked to try again after a verifier judges their first attempt incorrect.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44839v1
- **Key numbers:**
  - 27 reported value (%) — Reasoning models fix 27% of wrong attempts when shown the final response and a note that the attempt was judged incorrect. (source: https://arxiv.org/abs/2612.44839v1)
  - 8 reported value (%) — Adding the reasoning lowers this share to 8%. (source: https://arxiv.org/abs/2612.44839v1)
  - 90 reported value (%) — It does help when a correct attempt is wrongly judged incorrect: retries keep the correct answer 90% of the time, against 82% with the final response and 65% with only the answer. (source: https://arxiv.org/abs/2612.44839v1)
  - 82 reported value (%) — It does help when a correct attempt is wrongly judged incorrect: retries keep the correct answer 90% of the time, against 82% with the final response and 65% with only the answer. (source: https://arxiv.org/abs/2612.44839v1)
  - 65 reported value (%) — It does help when a correct attempt is wrongly judged incorrect: retries keep the correct answer 90% of the time, against 82% with the final response and 65% with only the answer. (source: https://arxiv.org/abs/2612.44839v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Language models are often asked to try again after a verifier judges their first attempt incorrect.; We vary only what the retry prompt shows, using open-weight models on math, multiple-choice and logic problems.; With the real verifiers we test, most rejections are right, so lost fixes outweigh this gain.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
