# SGBC: A Stackelberg Game for Bidding and Charge Correction

- Paper: [2612.44833](https://arxiv.org/abs/2612.44833v1)
- Authors: Luzhan Yuan, Jice Liu, Chao Mi, Linghui Meng, Yi Mao, Shengsheng Niu, Xin Zhu, Jie He, Zhangang Lin, Ching Law
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In auto-bidding systems, campaign-level objectives must be translated into impression-level bids while meeting cumulative delivery constraints. Since past delivery cannot be changed, a bid-only controller must use each bid both to reflect the value of the current impression and to correct accumulated constraint violations. This dual role creates dynamic entanglement, potentially degrading allocation efficiency. While post-auction charge correction can decouple these functions, its welfare implications and joint optimization with bidding remain underexplored. To address this, we develop a trajectory-level dynamic liquid welfare framework for bounded causal correction, deriving a finite-horizon performance guarantee. Furthermore, we formulate the strategic interaction between bidding and correction as a \textbf{S}tackelberg \textbf{G}ame for \textbf{B}idding and \textbf{C}harge correction (\textbf{SGBC}), where bidding acts as the leader and correction as the follower. For practical policy optimization, we propose BR-SGBC, a best-response procedure that integrates supervised leader warm-starting, follower optimization against a frozen leader and trust-region leader updates. Offline experiments show that BR-SGBC outperforms the strongest baseline in most dataset settings, while online A/B test yields statistically significant gains in platform revenue and social welfare.

## Summary (pipeline, original wording)

_No summary generated._
