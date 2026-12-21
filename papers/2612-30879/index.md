# Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs

- Paper: [2612.30879](https://arxiv.org/abs/2612.30879v1)
- Authors: Luca Müller, Rolf Drechsler
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.3859
- Topics: Language Models, Efficient LLMs, Reasoning & Agents, Systems & Efficiency

## Abstract

Formal verification is a standard part of circuit design, but its runtime is unpredictable in the general case. Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs). However, these bounds rest on long pen-and-paper case analyses over BDD sizes, and none of them has been proved by machine for all input widths. In this work, we formalize the adder results of previous PFV work in Lean 4 and Mathlib. On a semantic model of BDD size and of the cost of If-Then-Else (ITE) calls, we prove exact BDD sizes, functional correctness and polynomial verification cost for the Ripple Carry Adder (RCA), the Conditional Sum Adder (CoSA) and the Carry Lookahead Adder (CLA) over any prefix network, for every width. A Large Language Model (LLM) agent writes the proofs under human guidance, and the Lean kernel checks all of them. The formalization yields tighter upper bounds, $O(n^3)$ instead of $O(n^4)$ for the Kogge-Stone and Ladner-Fischer networks and a leading constant about 8.5x smaller for the CoSA. It also identifies and closes steps that previously published proofs leave implicit, such as an XOR operand order on which the degree of the bound depends. Measurements on CUDD for widths up to 1024 bits are consistent with all proved bounds. All Lean proofs are made publicly available.

## Summary (pipeline, original wording)

- **Problem:** Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs).
- **Method:** Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs).
- **Key result:** In this work, we formalize the adder results of previous PFV work in Lean 4 and Mathlib.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, these bounds rest on long pen-and-paper case analyses over BDD sizes, and none of them has been proved by machine for all input widths.
- **Datasets:** MATH
- **Equations (LaTeX):** $O(n^3)$; $O(n^4)$
- **Source:** https://arxiv.org/abs/2612.30879v1
- **Key numbers:**
  - 8.5 reported value (x) — The formalization yields tighter upper bounds, $O(n^3)$ instead of $O(n^4)$ for the Kogge-Stone and Ladner-Fischer networks and a leading constant about 8.5x smaller for the CoSA. (source: https://arxiv.org/abs/2612.30879v1)
  - 1024 reported value — Measurements on CUDD for widths up to 1024 bits are consistent with all proved bounds. (source: https://arxiv.org/abs/2612.30879v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Polynomial Formal Verification (PFV) addresses this problem by proving that the verification of a whole class of circuits takes polynomial time, e.g., with Binary Decision Diagrams (BDDs).; However, these bounds rest on long pen-and-paper case analyses over BDD sizes, and none of them has been proved by machine for all input widths.; In this work, we formalize the adder results of previous PFV work in Lean 4 and Mathlib.; On a semantic model of BDD size and of the cost of If-Then-Else (ITE) calls, we prove exact BDD sizes, functional correctness and polynomial verification cost for the Ripple Carry Adder (RCA), the Conditional Sum Adder (; It also identifies and closes steps that previously published proofs leave implicit, such as an XOR operand order on which the degree of the bound depends.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-30879/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-30879/index.md#reproduction-report)

```python
"""Generic scaffold for Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.30879"
PAPER_URL = "https://arxiv.org/abs/2612.30879v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
