# PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction

- Paper: [2612.48894](https://arxiv.org/abs/2612.48894v1)
- Authors: Tangtangfang Fang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3711
- Topics: Multimodal, Language Models, Evaluation & Benchmarks, Computer Vision

## Abstract

Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup. We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions over provenance-scoped handles (referencing source lines, inspected table grids, host-compiled expressions, and revision-bound citation candidates), while a deterministic host runtime materializes and verifies the document. We instantiate this interface in PaperGlass on scientific PDFs targeting self-contained, reflowable HTML, where real-browser inspection directly verifies rendered mathematics, link navigation, and narrow-viewport layout. With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. In a controlled formula serialization study, switching from direct MathML to host-compiled LaTeX cuts mean output tokens per session by 61.4% on Qwen4-35B-A3B and 66.1% on Qwen3.8 Flash Next. Code and evaluation artifacts are available at https://github.com/xiaoran007/PaperGlass.

## Summary (pipeline, original wording)

- **Problem:** We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions over provenance-scoped handles (referencing source lines, inspected table grids, host-compiled expressions, and revision-bound citation candidates), while a deterministic host runtime materializes and verifies the document.
- **Method:** Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup.
- **Key result:** With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48894v1
- **Key numbers:**
  - 35 reported value (B) — With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. (source: https://arxiv.org/abs/2612.48894v1)
  - 100 reported value (%) — With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. (source: https://arxiv.org/abs/2612.48894v1)
  - 0 reported value (%) — With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. (source: https://arxiv.org/abs/2612.48894v1)
  - 98.2 reported value (%) — Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. (source: https://arxiv.org/abs/2612.48894v1)
  - 97.9 reported value (%) — Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. (source: https://arxiv.org/abs/2612.48894v1)
  - 100 reported value (%) — Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. (source: https://arxiv.org/abs/2612.48894v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: control, deploy
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions over provenance-scoped handles (referencing source lines, inspected table grids, host-compiled expressions, ; We instantiate this interface in PaperGlass on scientific PDFs targeting self-contained, reflowable HTML, where real-browser inspection directly verifies rendered mathematics, link navigation, and narrow-viewport layout.; With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion.; In a controlled formula serialization study, switching from direct MathML to host-compiled LaTeX cuts mean output tokens per session by 61.4% on Qwen4-35B-A3B and 66.1% on Qwen3.8 Flash Next.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
