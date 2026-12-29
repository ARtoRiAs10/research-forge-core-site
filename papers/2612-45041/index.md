# A Utility-Grounded Language Model for Mode Choice Across Heterogeneous Travel Surveys

- Paper: [2612.45041](https://arxiv.org/abs/2612.45041v1)
- Authors: Tareq Alsaleh, Bilal Farooq
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We develop a utility-grounded language model (UGLM) for mode choice that learns from heterogeneous travel surveys within a single architecture while retaining survey-specific variables and explicitly accommodating missing information. A domain-specific survey language represents traveller characteristics, trip conditions and transport alternatives through a common vocabulary and grammar. The model combines two complementary learning heads through a shared decoder: an autoregressive language-modelling head that predicts successive tokens and a utility head grounded in random utility maximization theory that ensures behavioural consistency in responses to service attributes. The framework is evaluated using Swissmetro, London Passenger Mode Choice and Canadian Bridging Divides surveys, spanning nearly three decades and incorporating both stated and revealed preferences. Despite representing these distinct settings within a single model, UGLM achieves predictive performance competitive with leading survey-specific models on Swissmetro and London, reducing test cross-entropy relative to linear multinomial logit by 9.5% and 6.5%, respectively. Joint estimation further improves prediction on London relative to the same architecture estimated on London observations alone. The utility formulation supports the estimation of marginal utilities, elasticities and component-specific values of time, with a smooth extension providing continuous marginal responses. The findings establish the potential for cumulative learning across heterogeneous travel surveys while preserving the behavioural structure required for transport policy and scenario analysis.

## Summary (pipeline, original wording)

_No summary generated._
