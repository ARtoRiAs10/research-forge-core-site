# One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization

- Paper: [2612.46793](https://arxiv.org/abs/2612.46793v1)
- Authors: Adel Zakirov
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.3884
- Topics: Computer Vision, Generative Models, Efficient LLMs, Theory

## Abstract

A gray image admits many plausible colorings, yet the strongest fast colorizers are deterministic regressors, and colorizers that sample need tens of network evaluations or a large text-to-image prior. ColorMF is a conditional pixel mean-flow model: a transformer trained from scratch that maps a luminance image and noise to chrominance in one forward pass. On ImageNet, with a frozen DINOv3 input, the base model samples a colorization in 2.5 ms and is level with DDColor in CLIP features (FD 6.09 vs. 6.15) and 0.42 behind in Inception FID (5.32 vs. 4.90), while its samples differ from each other; the large model is ahead in CLIP features (5.76) and 0.08 behind in FID at 7.8 ms. The diffusion colorizers we run in the same pipeline take two to three orders of magnitude longer. In a blind study, 358 participants preferred the post-trained base model to DDColor in 55% of 3867 pairs (p=0.004). On genuine black-and-white photographs DDColor leaves 40% of the images essentially gray, and our model colorizes all but 0.15%. We report four findings from controlled experiments. (i) One step matches, in FID, integrating the learned flow to convergence, and more steps do not help. (ii) Guidance should contrast with a partially masked luminance through a projected direction; against an empty image it lowers FID only by over- or desaturating colors. (iii) Without pretrained features, FID improves with every model size from 4M to 410M parameters, and a frozen self-supervised encoder lowers it by 1.4 at fixed size. (iv) Diversity can be traded for accuracy at inference and by post-training; about half of the difference between two samples is a global tint, partly set by the low frequencies of the noise. Code and models: https://github.com/AdelZakirov/ColorMF

## Summary (pipeline, original wording)

- **Problem:** A gray image admits many plausible colorings, yet the strongest fast colorizers are deterministic regressors, and colorizers that sample need tens of network evaluations or a large text-to-image prior.
- **Method:** ColorMF is a conditional pixel mean-flow model: a transformer trained from scratch that maps a luminance image and noise to chrominance in one forward pass.
- **Key result:** On ImageNet, with a frozen DINOv3 input, the base model samples a colorization in 2.5 ms and is level with DDColor in CLIP features (FD 6.09 vs.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ImageNet
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46793v1
- **Key numbers:**
  - 2.5 reported value (ms) — On ImageNet, with a frozen DINOv3 input, the base model samples a colorization in 2.5 ms and is level with DDColor in CLIP features (FD 6.09 vs. (source: https://arxiv.org/abs/2612.46793v1)
  - 6.09 reported value — On ImageNet, with a frozen DINOv3 input, the base model samples a colorization in 2.5 ms and is level with DDColor in CLIP features (FD 6.09 vs. (source: https://arxiv.org/abs/2612.46793v1)
  - 6.15 reported value — 6.15) and 0.42 behind in Inception FID (5.32 vs. (source: https://arxiv.org/abs/2612.46793v1)
  - 0.42 reported value — 6.15) and 0.42 behind in Inception FID (5.32 vs. (source: https://arxiv.org/abs/2612.46793v1)
  - 5.32 reported value — 6.15) and 0.42 behind in Inception FID (5.32 vs. (source: https://arxiv.org/abs/2612.46793v1)
  - 4.9 reported value — 4.90), while its samples differ from each other; the large model is ahead in CLIP features (5.76) and 0.08 behind in FID at 7.8 ms. (source: https://arxiv.org/abs/2612.46793v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The diffusion colorizers we run in the same pipeline take two to three orders of magnitude longer.; We report four findings from controlled experiments.; (i) One step matches, in FID, integrating the learned flow to convergence, and more steps do not help.; (ii) Guidance should contrast with a partially masked luminance through a projected direction; against an empty image it lowers FID only by over- or desaturating colors.; (iii) Without pretrained features, FID improves with every model size from 4M to 410M parameters, and a frozen self-supervised encoder lowers it by 1.4 at fixed size.; (iv) Diversity can be traded for accuracy at inference and by post-training; about half of the difference between two samples is a global tint, partly set by the low frequencies of the noise.
- Inputs: paper abstract and metadata; dataset: ImageNet
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-46793/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-46793/index.md#reproduction-report)

```python
"""Generic scaffold for One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.46793"
PAPER_URL = "https://arxiv.org/abs/2612.46793v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
