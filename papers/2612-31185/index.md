# Hidden Transform Reuse as a Risk Factor for Multi-Exposure Face Template Linkage

- Paper: [2612.31185](https://arxiv.org/abs/2612.31185v1)
- Authors: Luigi Colluto, Manish Raj Moriche, Sani M. Abdullahi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Cancelable face templates are typically evaluated one record at a time, but in practice, an attacker may gain access to multiple protected records belonging to the same person. This study investigates whether the reuse of hidden transforms across multiple records increases linkage risk when attackers are trained on paired examples drawn from the same transform pool, using identity-disjoint training and testing. We evaluate IoM-GRP and PolyProtect on the MOBIO and SCface datasets under a fixed evaluation setup, considering one to ten exposures across three key scenarios: fresh keys, a shared key, and recurring transform pools. Across 672 trained endpoints, all eight prespecified pool-of-four comparisons show significant increases in linkage performance as the number of exposures grows, whereas all 56 fresh-key endpoints remain consistent with chance-level performance. Additional experiments using independently generated transform pools on MOBIO and FEI, together with exploratory BioHash experiments on MOBIO, FEI, LFW, and SCface, further demonstrate that the effect varies across datasets and protection mechanisms. Notably, increasing the transform pool size does not consistently reduce linkage risk. Finally, we introduce a key-scope reuse bound as a data-free indicator that can help identify potential implementation weaknesses during security audits. The utility of fresh-key configurations and the extent of linkage risk in real-world deployments remain open questions.

## Summary (pipeline, original wording)

_No summary generated._
