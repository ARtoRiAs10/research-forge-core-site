# Evolutionary-Potential-Aware Iterative Preference Learning for LLM-Based Automatic Heuristic Design

- Paper: [2612.37335](https://arxiv.org/abs/2612.37335v1)
- Authors: Jiawei Xu, Zhuo-Yong Huang, Feng-Feng Wei, Wei-Neng Chen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Automatic Heuristic Design (AHD) uses large language models (LLMs) to construct heuristics for complex optimization problems. Existing LLM adaptation methods largely learn from the immediate performance of generated heuristics, overlooking the longer-term evolutionary potential revealed by their descendants. Search trees naturally preserve parent--descendant relationships and the outcomes of subsequent exploration, providing preference supervision. We propose an evolutionary-potential-aware iterative preference learning framework for LLM-based AHD that converts this information into search-feedback signals. After each MCTS expansion, newly observed descendants update the Evolutionary Potential Score (EPS) of their ancestors; pairwise order reversals in local rankings then yield search-feedback preference pairs. These pairs encode future search value and complement adjacent on-policy preferences for the immediate quality of newly generated candidates. We use both signals to fine-tune a local LLM through direct preference optimization. The updated LLM subsequently guides MCTS exploration, closing the iterative search--learning loop. With shared operator weights and a quantized 7B model, MCTS-EPPL achieves the best LLM-based AHD result in eight of nine ACO task--scale settings and converges rapidly across all four tasks. Code is available at https://github.com/xu-0502/MCTS-EPPL.

## Summary (pipeline, original wording)

_No summary generated._
