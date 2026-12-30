# STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations

- Paper: [2612.35090](https://arxiv.org/abs/2612.35090v1)
- Authors: Emilio Vital Brazil, Victor Y. Shirasuna, Eduardo Soares, Nathaniel Park, Dmitry Zubarev, Vidushi Sharma, Indra Priyadarsini, Renato Cerqueira
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3641
- Topics: Language Models, Multimodal, Theory, Efficient LLMs

## Abstract

Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora. Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization across molecular encodings. To address this, we incorporate multiple textual representations, including SMILES, SELFIES, molecular formula, IUPAC name, InChI, serialized polymer graph (SPG), and electrolyte formulations, in a unified vocabulary to harness the strengths of each format. We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs. The model is pre-trained BERT-style on 588 million samples, a corpus of approximately 29 billion molecular tokens. It serves as a foundation for chemical language research, supporting molecular property prediction, classification, and translation between representations. Studies of the multimodal latent space indicate cross-representation alignment and show how different textual encodings of the same molecule converge toward a unified semantic representation. This shared space may give deeper insight into molecular structure, enhance generalization, and support a broad range of downstream applications. Code for training, fine-tuning, and inference is available at https://github.com/PUC-Behring-AI/materials/tree/main/models/str_bamba and model weights at https://huggingface.co/pbai/materials.str-bamba

## Summary (pipeline, original wording)

- **Problem:** Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora.
- **Method:** We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs.
- **Key result:** We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35090v1
- **Key numbers:**
  - 588 reported value — The model is pre-trained BERT-style on 588 million samples, a corpus of approximately 29 billion molecular tokens. (source: https://arxiv.org/abs/2612.35090v1)
  - 29 reported value — The model is pre-trained BERT-style on 588 million samples, a corpus of approximately 29 billion molecular tokens. (source: https://arxiv.org/abs/2612.35090v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, application, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization across molecular encodings.; To address this, we incorporate multiple textual representations, including SMILES, SELFIES, molecular formula, IUPAC name, InChI, serialized polymer graph (SPG), and electrolyte formulations, in a unified vocabulary to ; We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `generic_scaffold`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-core-site/prototypes/2612-35090/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-core-site/prototypes/2612-35090/index.md#reproduction-report)

```python
"""Generic scaffold for STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations.

No domain prototype template matched this paper, so this file intentionally does
NOT implement or claim to reproduce the paper's method. It is a starting point
for a human engineer.
"""

from __future__ import annotations

PAPER_ID = "2612.35090"
PAPER_URL = "https://arxiv.org/abs/2612.35090v1"


def status() -> dict[str, str]:
    return {
        "paper_id": PAPER_ID,
        "paper_url": PAPER_URL,
        "state": "not_reproduced",
        "note": "No matching domain prototype template; scaffold only.",
    }
```
