# ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model

- Paper: [2612.39131](https://arxiv.org/abs/2612.39131v1)
- Authors: Sait Furkan Teke
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3680
- Topics: Language Models, Efficient LLMs, Alignment & Safety

## Abstract

ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turkish chat, tool calling, answering from a given text, spoken replies and maths, keeping seven stages as weight blends chosen by paired tests and ending with a self-contrast preference pass against copying in follow-up turns. Against the unpruned Qwen3.5-2B instruct model in the same harness it is higher on TurkishMMLU (50.6 against 41.9), Turkish grade-school maths (61.2 against 42.1) and grounded answering in its trained format (XQuAD-tr F1 63.9 against 38.7), calls a tool on 1 of 150 requests that no offered tool fits (reference 44.0 percent), and is lower on English, code (HumanEval+ 29.3 against 50.6) and English IFEval, missing all four of its targets there; two 4B models are ahead on 16 of 24 and 15 of 20 rows. It also misses its targets on strict tool-call accuracy (54.0 against 60) and, with a one-message prompt that does not use its trained system text, on wrongly refused answerable questions (10.3 against at most 10), and the final pass reduced but did not remove copying on follow-up requests, where the model copied its previous reply on 132 of 218 such requests before the pass and on 48 after it. The 4-bit GGUF file (Q4_K_M) keeps 98.75 percent of the full-precision model's total score and meets our release rules, but misses one line of a long-document check by one item. Neither 3-bit file (Q3_K_M) passed the rules, and we release the one made with quantisation-aware distillation (96.47 percent) as a stated exception. Weights are released under Apache-2.0.

## Summary (pipeline, original wording)

- **Problem:** ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base.
- **Method:** We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turkish chat, tool calling, answering from a given text, spoken replies and maths, keeping seven stages as weight blends chosen by paired tests and ending with a self-contrast preference pass against copying in follow-up turns.
- **Key result:** ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base.
- **Claimed novelty:** ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** HumanEval, MATH, MMLU
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39131v1
- **Key numbers:**
  - 1.51 reported value — ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. (source: https://arxiv.org/abs/2612.39131v1)
  - 2 reported value (B) — ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. (source: https://arxiv.org/abs/2612.39131v1)
  - 20 reported value — We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turki (source: https://arxiv.org/abs/2612.39131v1)
  - 000 reported value — We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turki (source: https://arxiv.org/abs/2612.39131v1)
  - 1.652 reported value — We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turki (source: https://arxiv.org/abs/2612.39131v1)
  - 2.315 reported value — We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turki (source: https://arxiv.org/abs/2612.39131v1)

## Buildability

- Method family: distillation
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base.; We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and post-trained it for Turkish chat, tool callin; The 4-bit GGUF file (Q4_K_M) keeps 98.75 percent of the full-precision model's total score and meets our release rules, but misses one line of a long-document check by one item.; Neither 3-bit file (Q3_K_M) passed the rules, and we release the one made with quantisation-aware distillation (96.47 percent) as a stated exception.
- Inputs: paper abstract and metadata; dataset: HumanEval; dataset: MATH; dataset: MMLU
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-39131/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-39131/index.md#reproduction-report)

```python
"""Generic scaffold for ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.39131"
PAPER_URL = "https://arxiv.org/abs/2612.39131v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
