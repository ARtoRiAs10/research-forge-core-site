# RestoreJev: Learning Agentic Image Restoration with System One Decisions

- Paper: [2612.49100](https://arxiv.org/abs/2612.49100v1)
- Authors: Song Fei, Tian Ye, Sicheng Yang, Wenxue Li, Lei Zhu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Real-world photographs often exhibit interacting degradations, making restoration quality sensitive to the order of operations. For many restoration agents, planning with language or vision-language models and testing candidate tools introduce substantial inference latency. We introduce RestoreJev, which reformulates agentic image restoration as sequential decision making under Jev's System One paradigm. Given the current image and goal, RestoreJev predicts a probability distribution over 23 tools spanning eight degradation types and the option to stop in one forward pass. A tool's contribution to the final image depends on subsequent operations and the restoration goal. We therefore derive goal-conditioned supervision from offline trajectories evaluated for fidelity, perceptual quality, and a balance of both. At each state, we value each tool by the highest-scoring trajectory that applies it next. The resulting targets favor stopping when further gains are marginal. Across all three MiO100 degradation groups, RestoreJev achieves the lowest LPIPS in balanced mode and the highest scores on all three no-reference metrics in perceptual mode among all compared methods. With models preloaded, balanced RestoreJev delivers end-to-end speedups of about 60x over 4KAgent and 15x over AgenticIR. Project page: https://w2genai-lab.github.io/RestoreJev/

## Summary (pipeline, original wording)

_No summary generated._
