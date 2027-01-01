# Optimal Robust Pricing via Online Product Design

- Paper: [2612.50413](https://arxiv.org/abs/2612.50413v1)
- Authors: Kalana K. Kalupahana, Francesco Emanuele Stradi, Bart P. G. van Parys
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study deterministic robust pricing, where a seller repeatedly offers a good to buyers who share a common but unknown valuation. At each round, the seller posts a price and observes only whether the buyer purchases the good. In particular, the seller has to face the following trade-off: posting a price below the valuation earns less than the seller could have charged, while posting a price above it leads to a missed sale. In robust pricing, the seller must also account for the possibility that an adversary corrupts the purchase decision in up to $C$ of the $T$ rounds. We show that, when the seller knows $C$, the optimal regret for deterministic algorithms is $Θ\left(C+\frac{(C+1)\log\log T}{\log(C+2)}\right)$ for every $0\le C\le T$. Our approach builds on independent online product design, where the seller chooses both a product and its price. Specifically, we develop a regret-optimal exploration procedure for this problem and adapt it to robust pricing by maintaining $C+1$ virtual upper bounds on the valuation and using safety checks to detect corruptions. We also provide a matching lower bound, obtained by adapting the adversarial construction of Emamjomeh-Zadeh et al. (2021) for product design to any number of products and any horizon, and transferring it to robust pricing. Together, these results characterize the optimal dependence on $C$ and $T$ in the intermediate regime left open by the bounds of Gupta et al. (2025) and Kalupahana et al. (2026).

## Summary (pipeline, original wording)

_No summary generated._
