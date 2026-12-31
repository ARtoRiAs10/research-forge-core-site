# Typed Streaming Decisions for Proactive Video Interaction

- Paper: [2612.49003](https://arxiv.org/abs/2612.49003v1)
- Authors: Yifei Li, Pengyiang Liu, Dingyu Yao, Yuhan Zhu, Xiangyu Zeng, Qingyi Si, Chenxu Yang, Junhao Zhou, Jun Zhang, Tianyu Zhang, Zhuoxuan Li, Yiyi Wang, Qi Fu, He Tianyang, Canyu Li, Nan Duan, Jiaqi Wang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Proactive requests such as "tell me at every new cup lift" ask a streaming video assistant to decide when to respond. Polling an offline video model re-encodes the video for every request at every check. Speak-or-wait triggers couple event recognition with reporting decisions, so requests with different reporting rules cannot share recognition results and require separate inference. We observe that such requests can be served by closed questions with explicit rules over their evolving answers: "Is a cup being lifted?" supports reporting the first lift, every lift, or a count. We introduce StreamDecision, a family of streaming decision models. Given the video so far and a closed question, StreamDecision returns in one forward pass a probability for each candidate answer, such as lifted or resting; we call this distribution a typed decision. Trained on StreamD-340K, which asks each question at many cutoffs along a stream, the models follow how answers change as events begin, recur, and end. Each frame is encoded once into a shared cache that concurrent questions read without modification. StreamD-Harness compiles each request into questions and rules, and StreamD-Bench evaluates atomic streaming decisions. With a 27B planner, StreamD-Harness scores 56.8 on InteractionBench and leads every evaluated proactive model there and on IPIBench; with the planner, workload, and GPU budget fixed, it outperforms polling the same planner by 5.9 points. With a 2B decision model and an 8B planner, it still exceeds every evaluated proactive model on InteractionBench by 8.5 points. Models, data, and code will be released.

## Summary (pipeline, original wording)

_No summary generated._
