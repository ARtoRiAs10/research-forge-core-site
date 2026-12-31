# R-DiT: Recursive Diffusion Transformers

- Paper: [2612.48479](https://arxiv.org/abs/2612.48479v1)
- Authors: Hojung Jung, Youngrok Park, Sihyun Yu, Jaehyeong Jo, Sangwon Jang, Juhyeong Kim, Sangmin Bae, Se-Young Yun
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4079
- Topics: Generative Models, Multimodal, Efficient LLMs, Computer Vision

## Abstract

Diffusion models have primarily scaled along two axes: increasing the number of model estimations and increasing the capacity of the denoiser. The former exhibits diminishing returns as sampling depth grows, while the latter improves generation at the cost of increasingly large parameter and memory footprints. We introduce Recursive Diffusion Transformer (R-DiT), which introduces recursion depth as an additional compute-scaling axis. R-DiT repeatedly refines its hidden representation through shared Transformer blocks, increasing within-step computational depth without a proportional increase in the number of unique parameters. To make shared computation effective, we introduce recursion modulation, which conditions the denoiser jointly on diffusion time and recursion time. We further propose time-adaptive recursion, allocating different amounts of recursive computation across the denoising trajectory under a fixed compute budget. Remarkably, R-DiT achieves FIDs of 2.25 and 1.65 with only one and three Transformer blocks, respectively, on ImageNet $256\times256$. For text-to-image generation, scaling recursion within a single multimodal Transformer block improves GenEval from 13.46 to 81.12. Across image, language, and molecular diffusion, R-DiT consistently improves the quality-compute-parameter trade-off.

## Summary (pipeline, original wording)

- **Problem:** Diffusion models have primarily scaled along two axes: increasing the number of model estimations and increasing the capacity of the denoiser.
- **Method:** We introduce Recursive Diffusion Transformer (R-DiT), which introduces recursion depth as an additional compute-scaling axis.
- **Key result:** The former exhibits diminishing returns as sampling depth grows, while the latter improves generation at the cost of increasingly large parameter and memory footprints.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ImageNet
- **Equations (LaTeX):** $256\times256$
- **Source:** https://arxiv.org/abs/2612.48479v1
- **Key numbers:**
  - 2.25 reported value — Remarkably, R-DiT achieves FIDs of 2.25 and 1.65 with only one and three Transformer blocks, respectively, on ImageNet $256\times256$. (source: https://arxiv.org/abs/2612.48479v1)
  - 1.65 reported value — Remarkably, R-DiT achieves FIDs of 2.25 and 1.65 with only one and three Transformer blocks, respectively, on ImageNet $256\times256$. (source: https://arxiv.org/abs/2612.48479v1)
  - 256 reported value — Remarkably, R-DiT achieves FIDs of 2.25 and 1.65 with only one and three Transformer blocks, respectively, on ImageNet $256\times256$. (source: https://arxiv.org/abs/2612.48479v1)
  - 13.46 reported value — For text-to-image generation, scaling recursion within a single multimodal Transformer block improves GenEval from 13.46 to 81.12. (source: https://arxiv.org/abs/2612.48479v1)
  - 81.12 reported value — For text-to-image generation, scaling recursion within a single multimodal Transformer block improves GenEval from 13.46 to 81.12. (source: https://arxiv.org/abs/2612.48479v1)

## Buildability

- Method family: diffusion_sampler
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce Recursive Diffusion Transformer (R-DiT), which introduces recursion depth as an additional compute-scaling axis.; R-DiT repeatedly refines its hidden representation through shared Transformer blocks, increasing within-step computational depth without a proportional increase in the number of unique parameters.; To make shared computation effective, we introduce recursion modulation, which conditions the denoiser jointly on diffusion time and recursion time.; We further propose time-adaptive recursion, allocating different amounts of recursive computation across the denoising trajectory under a fixed compute budget.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-48479/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-48479/index.md#reproduction-report)

```python
"""Generic scaffold for R-DiT: Recursive Diffusion Transformers.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.48479"
PAPER_URL = "https://arxiv.org/abs/2612.48479v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
