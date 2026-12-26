# ATG for LLMs: A Lightweight Approach to Backpropagation-Free Fine-Tuning Inspired by Arithmetic Tensor Geometry

- Paper: [2612.34957](https://arxiv.org/abs/2612.34957v1)
- Authors: Takuya Fukatsu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3738
- Topics: Language Models, Evaluation & Benchmarks, Systems & Efficiency

## Abstract

Can a forward-only weight update teach a language model to produce a short, structured answer while preserving its predictions on other text? We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP. Inspired by arithmetic tensor geometry, we define a cost as the product of a Gram-matrix half-perimeter and a log participation ratio. At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 at 9B. Training counts match except for one answer at 9B. Much of the adaptation concerns response format. On 128 reviews the original 9B model already gave 121 correct sentences when we allowed leading blank lines and scored through the period. In a separate 0.8B experiment we held the columns fixed and used the cost to weight passages whose predictions we sought to preserve. At equal training accuracy and update norm, adding the half-perimeter to participation-based weights reduced mean next-token loss by 0.0016 nats per token across three corpora. SST-2 exact matches fell from 758 to 755. On a second sample of AG News and WikiText passages the same fitted weights reduced mean loss by 0.0008 nats per token. Both methods incurred higher loss than the original model. Neither evaluation established an improvement in the fraction of originally correct predictions retained after adaptation.

## Summary (pipeline, original wording)

- **Problem:** Can a forward-only weight update teach a language model to produce a short, structured answer while preserving its predictions on other text?
- **Method:** We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP.
- **Key result:** We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** AG News
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34957v1
- **Key numbers:**
  - 0.8 reported value (B) — We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP. (source: https://arxiv.org/abs/2612.34957v1)
  - 9 reported value (B) — We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP. (source: https://arxiv.org/abs/2612.34957v1)
  - 872 reported value — At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 a (source: https://arxiv.org/abs/2612.34957v1)
  - 756 reported value — At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 a (source: https://arxiv.org/abs/2612.34957v1)
  - 769 reported value — At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 a (source: https://arxiv.org/abs/2612.34957v1)
  - 0.8 reported value (B) — At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 a (source: https://arxiv.org/abs/2612.34957v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP.; Inspired by arithmetic tensor geometry, we define a cost as the product of a Gram-matrix half-perimeter and a log participation ratio.; On 128 reviews the original 9B model already gave 121 correct sentences when we allowed leading blank lines and scored through the period.; In a separate 0.8B experiment we held the columns fixed and used the cost to weight passages whose predictions we sought to preserve.; At equal training accuracy and update norm, adding the half-perimeter to participation-based weights reduced mean next-token loss by 0.0016 nats per token across three corpora.; On a second sample of AG News and WikiText passages the same fitted weights reduced mean loss by 0.0008 nats per token.
- Inputs: paper abstract and metadata; dataset: AG News
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
