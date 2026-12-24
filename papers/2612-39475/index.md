# RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics

- Paper: [2612.39475](https://arxiv.org/abs/2612.39475v1)
- Authors: Johannes Moll, Jean-Philippe Corbeil, Ruochen Li, Juampablo E. Heras Rivera, Jingsong Liu, Tristan Lemke, Lea Schumann, Lena Schmitzer, Jannik Kahmann, Era Stambollxhiu, Celine Dürner, Yidan Zhang, Baojie Wen, Catherine Po Ling Chan, Sara Haseli, Joe O'Sullivan, Thaddeus Wright, Napas Tiras, Jiale Yu, Ayako Ura, Abiram Sandralegar, Lukas Sveikata, Douglas Teodoro, Han Li, Yuan Bi, Alison Noble, Nassir Navab, Mehmet Kurt, Jalal Andre, Daniel Rückert, Paul Vozila, Asma Ben Abacha, Lisa C. Adams, Keno K. Bressem
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3778
- Topics: Evaluation & Benchmarks, Alignment & Safety, Systems & Efficiency

## Abstract

Report generation now extends beyond chest X-ray to CT, MRI, ultrasound and histopathology. However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested. No public expert-annotated set rates both the overall quality and individual aspects of system outputs from several modalities and body regions with one rubric. We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies. Its seven subsets cover chest X-ray, chest CT, head CT, brain MRI, brain tumor MRI, ultrasound of the breast, thyroid and liver, and histopathology of endometrial carcinoma. The candidates are outputs of 24 report generation systems, supplemented in two subsets by candidates constructed from report text. Sixteen physicians rate the candidates against their references for overall quality, completeness, correctness, agreement on the main diagnosis, safety risk and presentation. Inter-physician agreement on overall quality ranges from 0.48 to 0.93 in Spearman's rho across subsets. We evaluate 17 metrics within each subset, with inter-physician agreement as the benchmark for metric-physician agreement. Pooled over the five subsets with 200 pairs, none of the 13 metrics evaluated in all of them matches inter-physician agreement, and the best falls short by 0.11. The leading metrics differ between subsets. We release the candidate reports, physician ratings and per-case metric scores of six subsets, divided into development and test data.

## Summary (pipeline, original wording)

- **Problem:** However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested.
- **Method:** We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies.
- **Key result:** We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39475v1
- **Key numbers:**
  - 802 reported value — We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies. (source: https://arxiv.org/abs/2612.39475v1)
  - 301 reported value — We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies. (source: https://arxiv.org/abs/2612.39475v1)
  - 24 reported value — The candidates are outputs of 24 report generation systems, supplemented in two subsets by candidates constructed from report text. (source: https://arxiv.org/abs/2612.39475v1)
  - 0.48 reported value — Inter-physician agreement on overall quality ranges from 0.48 to 0.93 in Spearman's rho across subsets. (source: https://arxiv.org/abs/2612.39475v1)
  - 0.93 reported value — Inter-physician agreement on overall quality ranges from 0.48 to 0.93 in Spearman's rho across subsets. (source: https://arxiv.org/abs/2612.39475v1)
  - 17 reported value — We evaluate 17 metrics within each subset, with inter-physician agreement as the benchmark for metric-physician agreement. (source: https://arxiv.org/abs/2612.39475v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies.; The candidates are outputs of 24 report generation systems, supplemented in two subsets by candidates constructed from report text.; We evaluate 17 metrics within each subset, with inter-physician agreement as the benchmark for metric-physician agreement.; Pooled over the five subsets with 200 pairs, none of the 13 metrics evaluated in all of them matches inter-physician agreement, and the best falls short by 0.11.; We release the candidate reports, physician ratings and per-case metric scores of six subsets, divided into development and test data.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
