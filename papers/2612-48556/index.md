# Binary Attention: Towards Computationally Efficient Large Language Models

- Paper: [2612.48556](https://arxiv.org/abs/2612.48556v1)
- Authors: Vibhuti Kumari
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Self-attention is the core mechanism of the Transformer architecture, upon which most modern Large Language Models (LLMs) are built. However, standard self-attention exhibits high time and memory complexity, particularly for long input sequences. Pairwise dot-product computations between Query and Key vectors primarily determine the time complexity of standard self-attention. These computations capture the relationships between tokens in an input sequence. My research is based on the hypothesis that every token may not need to interact with every other token in the input sequence. By reducing token-to-token interactions, my primary research objective is to reduce the time complexity of self-attention while maintaining and potentially enhancing overall model performance. I propose a simple and flexible attention mechanism, termed Binary Attention, inspired by binary search. Unlike conventional self-attention, in which every token computes attention scores against all other tokens in the input sequence, my proposed approach progressively narrows the search space through selective contextual evaluation. By progressively reducing the search space at each iteration, I aim to eliminate exhaustive Query-Key comparisons and reduce the computational requirements of conventional self-attention. The proposed Binary Attention mechanism is designed to reduce both time and space complexity from O(n^2) to \(O(n \log n)\), while preserving contextual representations and minimizing potential performance degradation.

## Summary (pipeline, original wording)

_No summary generated._
