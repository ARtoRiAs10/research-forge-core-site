# Contrastive Self-Distillation from User Feedback

- Paper: [2612.35151](https://arxiv.org/abs/2612.35151v1)
- Authors: Changyue Wang, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model re-scores the preceding response, and the resulting token-level score change is distilled back into the model. Although distilling this score change yields strong empirical gains, we show that the change itself contains a systematic confound: even empty templates or unrelated messages induce sizable, response-dependent score shifts. Directly distilling the full score change therefore writes this component into the update, which is unrelated to the current feedback. Theoretically, we show that this component is message-independent and enters the score additively, so it cancels when scores under the real message are contrasted with those under randomly sampled reference messages, without estimating it. Building on this result, we propose CoSD (Contrastive Self-Distillation), which distills how much more the real message shifts the model's scores than a few reference messages from other interactions, requiring no external reward model, preference annotations, or additional generation. Furthermore, CoSD allows cross-session user history to inform how the current message is interpreted. Since message-independent effects of the shared context cancel in the contrast, all branches can condition on user history without distilling the user-dependent normalization it introduces. Extensive experiments across multiple backbone models, two real-world interaction corpora, and both on- and off-policy training show that CoSD improves over the initial model and outperforms SDPO.

## Summary (pipeline, original wording)

_No summary generated._
