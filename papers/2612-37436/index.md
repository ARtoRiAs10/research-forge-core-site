# AURA: An Autonomous Retouching Agent with Photographic Visual Thinking

- Paper: [2612.37436](https://arxiv.org/abs/2612.37436v1)
- Authors: Shuaizheng Liu, Fangzhou Han, Jiarong Liao, Yujing Sun, Lingchen Sun, Ruibin Li, Xinyu Wei, Jie Liang, Hui Zeng, Xindong Zhang, Lei Zhang
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3672
- Topics: Language Models, Reasoning & Agents, Reinforcement Learning, Evaluation & Benchmarks

## Abstract

Professional image retouching is a sequential and reasoning-driven process. Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome. Recent MLLM-empowered retouching agents either predict global parameters or respond to user-provided retouching instructions. Although showing impressive results, they lack the capacity for autonomous sequential reasoning and fall short of fine-grained local control. We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers. Given an input photograph, AURA autonomously assesses the scene and proceeds progressively. At each step, it reasons about what to retouch, executes the adjustment, and feeds the result back as visual context for next-step reasoning, forming a fine-grained visual chain-of-thought that evolves with the image. To support AURA, we contribute the first expert-annotated long-horizon retouching trajectory dataset, where expert photographers edit the input image from scratch with deliberate artistic intent. Based on this dataset, we train AURA in two stages: supervised fine-tuning to learn the retouching trajectory, followed by GRPO-retouching, an agentic reinforcement learning stage that optimizes for perceptual quality and tool accuracy. Our experiments demonstrate that AURA consistently outperforms existing methods in both quantitative metrics and user studies, enabling one-click professional retouching and democratizing masterpiece-quality retouching previously accessible only to skilled experts. The dataset, model, and code are publicly available at https://github.com/PolyU-VCLab/AURA.

## Summary (pipeline, original wording)

- **Problem:** Professional image retouching is a sequential and reasoning-driven process.
- **Method:** We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers.
- **Key result:** Our experiments demonstrate that AURA consistently outperforms existing methods in both quantitative metrics and user studies, enabling one-click professional retouching and democratizing masterpiece-quality retouching previously accessible only to skilled experts.
- **Claimed novelty:** Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** The
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37436v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual; We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers.; At each step, it reasons about what to retouch, executes the adjustment, and feeds the result back as visual context for next-step reasoning, forming a fine-grained visual chain-of-thought that evolves with the image.; To support AURA, we contribute the first expert-annotated long-horizon retouching trajectory dataset, where expert photographers edit the input image from scratch with deliberate artistic intent.; Based on this dataset, we train AURA in two stages: supervised fine-tuning to learn the retouching trajectory, followed by GRPO-retouching, an agentic reinforcement learning stage that optimizes for perceptual quality an
- Inputs: paper abstract and metadata; dataset: The
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-37436/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-37436/index.md#reproduction-report)

```python
"""Generic scaffold for AURA: An Autonomous Retouching Agent with Photographic Visual Thinking.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.37436"
PAPER_URL = "https://arxiv.org/abs/2612.37436v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
