# Trust, Override, or Refine? Rethinking Actor-Verifier Collaboration for GUI Grounding

- Paper: [2612.48395](https://arxiv.org/abs/2612.48395v1)
- Authors: Qian Zha, Jiaxing Zhao, Hanwen Wang, Shaoteng Liu, Yuzhen Lei, Shuangxue Liu, Hongbin Xie, Xuan Song
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When should a graphical user interface (GUI) agent change its click after verification? A verifier can promote the intended control, move a correct click to a distractor, or rank a set of proposals that all miss the target. On 600 ScreenSpot-Pro instructions, reranking fixes 42 errors and introduces 26. In 310 of the 350 cases where both predictions fail, none of the initial proposals reaches the target. We introduce TOR (Trust, Override, or Refine), a training-free policy that separates the decision to search from the decision to replace a click. A low top verifier score triggers a search at multiple scales. Otherwise, a challenger must outscore the original click at its exact location by a fixed margin. Across eight actors and four desktop benchmarks, TOR improves mean accuracy from 32.02% with verifier reranking to 35.11%, with gains for every actor. It searches on 26.45% of predictions. On these inputs, search raises candidate coverage from 9.89% to 30.90% and accuracy from 5.70% to 19.16%. A separate replay with equal search budgets shows that selecting which inputs to refine contributes 1.02 percentage points over uniform sampling.

## Summary (pipeline, original wording)

_No summary generated._
