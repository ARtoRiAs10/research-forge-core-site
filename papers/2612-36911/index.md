# KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances

- Paper: [2612.36911](https://arxiv.org/abs/2612.36911v1)
- Authors: Ya Zhang, Junyi Zhang, Yangming Xu
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

On a multi-user agent appliance, the LLM inference engine must handle peak demand within each server's fixed HBM and DRAM budget. For each prompt, the baseline CPU offloading policy writes all complete key--value (KV) blocks missing from host DRAM, regardless of when the session may return. When sessions compete for space in a full cache, the engine evicts the least recently used eligible blocks. One session's writes can thus displace a prefix another session needs sooner, forcing recomputation. To reduce such evictions, we propose KV Revisit, a session-aware write admission policy. Under DRAM pressure, it bases write admission on the number of prompt blocks observed across the pool during a session's last pause. In high-contention replays, KV Revisit reduced DRAM writes by 57.57\% and prefill tokens by 17.50\% relative to the baseline. In hardware tests, the largest P95 reductions were 19.50\% for time to first token, 9.18\% for time per output token, and 18.75\% for end-to-end latency.

## Summary (pipeline, original wording)

_No summary generated._
