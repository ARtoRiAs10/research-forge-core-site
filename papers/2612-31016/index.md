# Incoherent Feedback: Eliminating Residual-Stream Massive Activations in Orthogonalized Pretraining

- Paper: [2612.31016](https://arxiv.org/abs/2612.31016v1)
- Authors: Peng Xu, Jiacheng Sun
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3449
- Topics: Theory, Language Models, Efficient LLMs, Retrieval & RAG

## Abstract

Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW. We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary biases), head-side AdamW breaks rotational symmetry, and shared coordinates feed that axis back into the trunk. We cut this loop with HadaSmooth, a fixed Kronecker Hadamard rotation between final normalization and the output head, supplying the missing boundary piece for orthogonalized pretraining. HadaSmooth adds zero parameters, adds negligible overhead, and folds algebraically into the head (Wdeploy <- WH) for zero-overhead inference. In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. 58.92%), and reduces integer PTQ degradation up to 25.4x (29.6x with Frozen-γ). Code: https://github.com/BellXP/HadaSmooth.

## Summary (pipeline, original wording)

- **Problem:** Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW.
- **Method:** We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary biases), head-side AdamW breaks rotational symmetry, and shared coordinates feed that axis back into the trunk.
- **Key result:** Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy because embeddings and the output head remain on AdamW.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31016v1
- **Key numbers:**
  - 9 reported value (B) — Even when every trunk matrix of a 9B Mixtureof-Experts Transformer uses rotation-equivariant Muon, one late-layer residual coordinate still absorbs nearly half of the final normalization input energy  (source: https://arxiv.org/abs/2612.31016v1)
  - 9 reported value (B) — In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. (source: https://arxiv.org/abs/2612.31016v1)
  - 54 reported value (x) — In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. (source: https://arxiv.org/abs/2612.31016v1)
  - 8.5 reported value (x) — In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. (source: https://arxiv.org/abs/2612.31016v1)
  - 59.61 reported value (%) — In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs. (source: https://arxiv.org/abs/2612.31016v1)
  - 58.92 reported value (%) — 58.92%), and reduces integer PTQ degradation up to 25.4x (29.6x with Frozen-γ). (source: https://arxiv.org/abs/2612.31016v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We trace these massive activations to a three-link feedback loop with the language-model head: cross-entropy calibration injects a token-shared gradient along the hidden-state mean (with or without explicit vocabulary bi; We cut this loop with HadaSmooth, a fixed Kronecker Hadamard rotation between final normalization and the output head, supplying the missing boundary piece for orthogonalized pretraining.; In 9B pretraining, HadaSmooth cuts late-layer top-1 channel energy by 54x and peak amplitude by 8.5x, matches bf16 loss and zero-shot accuracy (59.61% vs.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
