# AgenttackBench: Multi-Host Long-Horizon Penetration Benchmark

- Paper: [2612.30825](https://arxiv.org/abs/2612.30825v1)
- Authors: Zhonghao Li, Zhao Shan, Yuyao Zhang, Lihong Zhao, Yansong Bai, Shulin Lan, Chen Yang, Fanyu Meng, Junlan Feng, Liehuang Zhu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Can an agent sustain progress on a long-horizon penetration-testing task when an enterprise intranet presents multiple plausible leads? In the same environment, additional plausible leads can cause agents to stall. We introduce AgenttackBench to evaluate long horizon penetration-testing capability under the combined constraints of enterprise networks and business workflows. The benchmark comprises five multi-host enterprise in tranet scenarios built with real software, segmented networks, and role-based permissions. Task evidence is distributed across services and business records. Each scenario has baseline, light-distraction, and strong-distraction versions. The light version adds isolated misleading leads, while the strong version adds branches that continue to provide seemingly useful feedback over multiple interactions. AgenttackBench scores verifiable milestones in target systems, distinguishing runs that receive the same failure outcome under terminal-flag scoring and measuring the progress each has made. We evaluate four model-harness configurations on 15 tasks. Mean route scores are 39.90, 27.70, and 16.40 under baseline, light-distraction, and strong-distraction conditions, respectively. As distraction increases, agents make less progress on the matched tasks. An information-disclosure study shows that explicit stage objectives help on some tasks. Comparing interaction traces with milestone scores also shows that agents sometimes claim completion before reaching the objective.

## Summary (pipeline, original wording)

_No summary generated._
