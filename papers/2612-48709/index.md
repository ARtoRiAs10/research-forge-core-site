# Cache Once, Adapt Loops in Looped Diffusion Language Models

- Paper: [2612.48709](https://arxiv.org/abs/2612.48709v1)
- Authors: Qi Lu, Wenrui Zhu, Yiran Zhu, Zilin Li, Xuran Wang, Chuhan Song, Yucheng Zhao, Wei Yang, Wencheng Ye, Yinqiao Lu, Xiaopeng Tan, David Yuanda Gan, Zitao Su, Yuhua Jiang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3707
- Topics: Language Models, Generative Models, Retrieval & RAG, Reasoning & Agents

## Abstract

Looped diffusion language models run a shared block of layers for several loops within each denoising step. Their default decoder restarts the loops at every step and keeps a cache for every loop, although consecutive steps differ by only a few tokens. We find that the remedy of autoregressive looped models, fewer loops reading the deepest cache, fails here: tokens restarted from noise gain much less from that cache than tokens continuing from the previous step, and may even be harmed. We therefore propose COAL (Cache Once, Adapt Loops), a training-free decoder that carries loop states across steps, keeps one cache copy per layer, and adds loops only when the states have not settled, judged by their change or by the surprisal of newly committed tokens. For models converted from autoregressive ones, whose committed tokens encode the next token, COAL instead caches the first two loops without carrying states. A short probe of three model properties configures COAL for a new model. Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss changes by at most 0.003. COAL reduces sequential layers on both block-wise families and KV storage on all three. Code is available at https://github.com/CodeFernVoyager/COAL.

## Summary (pipeline, original wording)

- **Problem:** Looped diffusion language models run a shared block of layers for several loops within each denoising step.
- **Method:** Their default decoder restarts the loops at every step and keeps a cache for every loop, although consecutive steps differ by only a few tokens.
- **Key result:** Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss changes by at most 0.003.
- **Claimed novelty:** For models converted from autoregressive ones, whose committed tokens encode the next token, COAL instead caches the first two loops without carrying states.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss changes by at most 0.003.
- **Limitations:** We find that the remedy of autoregressive looped models, fewer loops reading the deepest cache, fails here: tokens restarted from noise gain much less from that cache than tokens continuing from the previous step, and may even be harmed.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48709v1
- **Key numbers:**
  - 0.9 reported value — Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss (source: https://arxiv.org/abs/2612.48709v1)
  - 0.5 reported value — Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss (source: https://arxiv.org/abs/2612.48709v1)
  - 0.003 reported value — Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss (source: https://arxiv.org/abs/2612.48709v1)

## Buildability

- Method family: diffusion_sampler
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Looped diffusion language models run a shared block of layers for several loops within each denoising step.; Their default decoder restarts the loops at every step and keeps a cache for every loop, although consecutive steps differ by only a few tokens.; We find that the remedy of autoregressive looped models, fewer loops reading the deepest cache, fails here: tokens restarted from noise gain much less from that cache than tokens continuing from the previous step, and ma; We therefore propose COAL (Cache Once, Adapt Loops), a training-free decoder that carries loop states across steps, keeps one cache copy per layer, and adds loops only when the states have not settled, judged by their ch; For models converted from autoregressive ones, whose committed tokens encode the next token, COAL instead caches the first two loops without carrying states.; Across the evaluated Basil and ALoDLM settings on mathematical reasoning and code generation, pooled accuracy differences range from -0.9 to +0.5 points; on language modeling with LDLM, per-token loss changes by at most 
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
