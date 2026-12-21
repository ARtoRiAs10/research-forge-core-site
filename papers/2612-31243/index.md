# From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration

- Paper: [2612.31243](https://arxiv.org/abs/2612.31243v1)
- Authors: Wanyu Du, Sandesh Swamy, Min Bai
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open. It admits multiple valid interpretations, such as ''amount > $10,000'' or ''amount > max_daily_amount'', each yielding a different enforcement outcome. Most systems either commit to a single translation and risk misalignment with user intent, or reject the input without actionable feedback. We present a two-stage disambiguation system that detects ambiguous policies and generates schema-grounded candidates to guide users toward their intended interpretation. For evaluation, we introduce an ambiguity taxonomy and a schema-grounded data generation framework that synthesizes a benchmark of 2K policies. We compare our system against two baselines that mirror how current systems behave: best-guess translation and direct rejection. Empirical experiments show that best-guess translation silently mistranslates 44.3% of ambiguous statements, while direct rejection is safe but declines nearly all of them. Our system holds mistranslation to 12.1% and recovers the intended interpretation for 84.3% of ambiguous statements, giving the highest net task utility (0.74, versus 0.53 for best-guess translation and 0.56 for direct rejection).

## Summary (pipeline, original wording)

_No summary generated._
