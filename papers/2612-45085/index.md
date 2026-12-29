# Reading Activation States for Early Hyperparameter Selection

- Paper: [2612.45085](https://arxiv.org/abs/2612.45085v1)
- Authors: Alberto Fernández-Hernández, Jose I. Mestre, Cristian Pérez-Corral, Manuel F. Dolz, Enrique S. Quintana-Ortí
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When choosing learning rates and regularization strengths, a limited training budget may allow only a few candidate runs to finish. We study how to choose which runs to continue using measurements collected early in training. Our rule combines early task evaluation with information about how activation states vary across inputs. For each monitored hidden unit, we count how often its response is positive and how often it is nonpositive across inputs. We use the less frequent state to quantify variation, average within each monitored layer or block, and take the geometric mean across modules, $G$. We establish its state-variation interpretation and conditions under which this variation supports useful local output corrections. The selector ranks candidates by early evaluation and adds, with weight $1/2$, their rank by $G$ (higher $G$ ranks better). On 1,104 completed runs across 23 experiments and five learning families, we compare early choices with the best configurations available after full training. Across 368 decisions, the rule reduces mean selection regret by 27.40%, from 3.91% to 2.84% of the candidate-objective range. Average regret in the worst 25% and 5% of decisions falls by 27.53% and 25.34%, respectively.

## Summary (pipeline, original wording)

_No summary generated._
