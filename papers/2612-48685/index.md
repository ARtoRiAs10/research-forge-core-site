# Where Should the LoRA Rank Go? Layer-wise Capacity Placement under Sequential Fine-Tuning

- Paper: [2612.48685](https://arxiv.org/abs/2612.48685v1)
- Authors: Matheus Costa Monteiro, Marcos Pires Matubara
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.4015
- Topics: Efficient LLMs, Language Models, Evaluation & Benchmarks

## Abstract

Does moving a fixed budget of low-rank adaptation (LoRA) parameters across Transformer layers change what a model retains during sequential fine-tuning? We compare uniform ranks with three allocations that concentrate rank in the early, middle or late third of Qwen3-4B-Instruct-2507. Each uses 5,898,240 trainable parameters. We train one adapter per run on instruction following and mathematics in both orders. When instructions come first, subsequent mathematics training reduces IFEval accuracy by 0.74 percentage points with uniform ranks and by 1.85, 2.03 and 3.14 points with early, middle and late concentration. In the reverse order, changes on GSM8K range from -0.45 to +0.30 points. All eight first-task scores fall below the initial checkpoint after the first stage. For each allocation, both benchmarks finish higher when their corresponding task comes last, yet 15 of 16 final scores remain below baseline. These single-seed results distinguish retention from initial transfer and give no consistent advantage to concentrating rank in one region.

## Summary (pipeline, original wording)

- **Problem:** Does moving a fixed budget of low-rank adaptation (LoRA) parameters across Transformer layers change what a model retains during sequential fine-tuning?
- **Method:** We train one adapter per run on instruction following and mathematics in both orders.
- **Key result:** We compare uniform ranks with three allocations that concentrate rank in the early, middle or late third of Qwen3-4B-Instruct-2507.
- **Claimed novelty:** When instructions come first, subsequent mathematics training reduces IFEval accuracy by 0.74 percentage points with uniform ranks and by 1.85, 2.03 and 3.14 points with early, middle and late concentration.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** For each allocation, both benchmarks finish higher when their corresponding task comes last, yet 15 of 16 final scores remain below baseline.
- **Datasets:** GSM8K, MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48685v1
- **Key numbers:**
  - 4 reported value (B) — We compare uniform ranks with three allocations that concentrate rank in the early, middle or late third of Qwen3-4B-Instruct-2507. (source: https://arxiv.org/abs/2612.48685v1)
  - 2507 reported value — We compare uniform ranks with three allocations that concentrate rank in the early, middle or late third of Qwen3-4B-Instruct-2507. (source: https://arxiv.org/abs/2612.48685v1)
  - 898 reported value — Each uses 5,898,240 trainable parameters. (source: https://arxiv.org/abs/2612.48685v1)
  - 240 reported value — Each uses 5,898,240 trainable parameters. (source: https://arxiv.org/abs/2612.48685v1)
  - 0.74 reported value (percent) — When instructions come first, subsequent mathematics training reduces IFEval accuracy by 0.74 percentage points with uniform ranks and by 1.85, 2.03 and 3.14 points with early, middle and late concent (source: https://arxiv.org/abs/2612.48685v1)
  - 1.85 reported value — When instructions come first, subsequent mathematics training reduces IFEval accuracy by 0.74 percentage points with uniform ranks and by 1.85, 2.03 and 3.14 points with early, middle and late concent (source: https://arxiv.org/abs/2612.48685v1)

## Buildability

- Method family: lora
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We compare uniform ranks with three allocations that concentrate rank in the early, middle or late third of Qwen3-4B-Instruct-2507.; We train one adapter per run on instruction following and mathematics in both orders.; When instructions come first, subsequent mathematics training reduces IFEval accuracy by 0.74 percentage points with uniform ranks and by 1.85, 2.03 and 3.14 points with early, middle and late concentration.; All eight first-task scores fall below the initial checkpoint after the first stage.
- Inputs: paper abstract and metadata; dataset: GSM8K; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-48685/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-48685/index.md#reproduction-report)

```python
"""Generic scaffold for Where Should the LoRA Rank Go? Layer-wise Capacity Placement under Sequential Fine-Tuning.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.48685"
PAPER_URL = "https://arxiv.org/abs/2612.48685v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
