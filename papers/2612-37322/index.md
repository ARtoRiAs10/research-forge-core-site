# Recursive Label-Driven Retrieval for Multi-Hop Question Answering

- Paper: [2612.37322](https://arxiv.org/abs/2612.37322v1)
- Authors: Sara Mazaheri, Ali Dadashzadeh, Arash Niroomand Alankesh, Renata Dividino
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3782
- Topics: Language Models, Retrieval & RAG, Evaluation & Benchmarks, Systems & Efficiency

## Abstract

Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query. This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps. We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framework that progressively expands the retrieval space using entities extracted from the query and previously retrieved documents. Given a query, REGLAR first extracts query-relevant entities and retrieves documents whose labels match these entities. It then re-extracts entities from the retrieved evidence and uses the expanded entity set to guide subsequent retrieval rounds. We evaluate fixed recursion depths and a convergent variant that continues until no new labels are identified, allowing us to study the effect of recursive expansion on multi-hop evidence discovery. Experiments on 2WikiMultiHopQA, HotpotQA, and MuSiQue using GPT-4.1-mini show that recursive label-driven retrieval improves answer quality over non-recursive label retrieval, with the largest gains occurring from the initial recursive expansion. The convergent variant reaches 72.60% EM and 78.50% F1 on 2WikiMultiHopQA, while deeper fixed-depth expansion produces smaller and non-monotonic changes. Additional evaluation with Qwen3-8B as the reader shows that the gain from recursive expansion is not limited to a single reader model. The code, prompts, and implementation details are publicly available at https://github.com/mehrshaad/REGLAR.

## Summary (pipeline, original wording)

- **Problem:** Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents.
- **Method:** We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framework that progressively expands the retrieval space using entities extracted from the query and previously retrieved documents.
- **Key result:** Experiments on 2WikiMultiHopQA, HotpotQA, and MuSiQue using GPT-4.1-mini show that recursive label-driven retrieval improves answer quality over non-recursive label retrieval, with the largest gains occurring from the initial recursive expansion.
- **Claimed novelty:** Given a query, REGLAR first extracts query-relevant entities and retrieves documents whose labels match these entities.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** HotpotQA
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37322v1
- **Key numbers:**
  - 4.1 reported value — Experiments on 2WikiMultiHopQA, HotpotQA, and MuSiQue using GPT-4.1-mini show that recursive label-driven retrieval improves answer quality over non-recursive label retrieval, with the largest gains o (source: https://arxiv.org/abs/2612.37322v1)
  - 72.6 reported value (%) — The convergent variant reaches 72.60% EM and 78.50% F1 on 2WikiMultiHopQA, while deeper fixed-depth expansion produces smaller and non-monotonic changes. (source: https://arxiv.org/abs/2612.37322v1)
  - 78.5 reported value (%) — The convergent variant reaches 72.60% EM and 78.50% F1 on 2WikiMultiHopQA, while deeper fixed-depth expansion produces smaller and non-monotonic changes. (source: https://arxiv.org/abs/2612.37322v1)
  - 8 reported value (B) — Additional evaluation with Qwen3-8B as the reader shows that the gain from recursive expansion is not limited to a single reader model. (source: https://arxiv.org/abs/2612.37322v1)

## Buildability

- Method family: retrieval
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query.; This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps.; We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framework that progressively expands the retrieval space using entities extracted from the query and previously retrieved documents.; Given a query, REGLAR first extracts query-relevant entities and retrieves documents whose labels match these entities.; It then re-extracts entities from the retrieved evidence and uses the expanded entity set to guide subsequent retrieval rounds.; We evaluate fixed recursion depths and a convergent variant that continues until no new labels are identified, allowing us to study the effect of recursive expansion on multi-hop evidence discovery.
- Inputs: paper abstract and metadata; dataset: HotpotQA
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-37322/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-37322/index.md#reproduction-report)

```python
"""Generic scaffold for Recursive Label-Driven Retrieval for Multi-Hop Question Answering.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.37322"
PAPER_URL = "https://arxiv.org/abs/2612.37322v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
