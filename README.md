# What Does Volatility Forecast? Downside States and Factor Timing

Public companion to the working paper

> **Mao, Y., Tang, X., and Zhao, F.** *What Does Volatility Forecast? Downside States and Factor Timing.*  Working paper.

*(Previously circulated as "Timing the Downside: Managed Portfolios as Cost-Sensitive Classification".)*

## What the paper does

Volatility predicts factor **means** weakly, but it predicts **downside states** and **tail magnitudes** strongly. We therefore re-frame the volatility-managed-portfolio literature as a **cost-sensitive classification problem**. Where existing work treats volatility as the *quantity* of risk to be scaled away, we treat it as a **state variable** (ICAPM-style) that predicts the *probability of a downside*.

The threshold separating "downside state" from "no action" is set by the relative cost of the two errors — holding through a downturn vs. cutting before a rally — estimated in real time from the forecast conditional tails and valued through the investor's utility, so it reflects both predictable tail asymmetry and risk aversion. Nothing in the rule looks ahead.

The paper unfolds in three layers:

1. Conditioning on the predicted downside state, even a simple **fixed cut** beats buy-and-hold.
2. Scaling the cut by the predicted *probability* of a downside — the classifier's confidence — improves performance further.
3. A **skill-weighted multifactor portfolio** (in the spirit of DeMiguel et al., 2024) improves performance further still. The investor faces Bayesian model uncertainty but **learns from the market**.

## Results

- Sharpe ratios rise for **all nine** major equity factors.
- The equal-weight nine-factor portfolio's Sharpe ratio goes from **1.26 to 1.74**.
- Because the rule never scales factor exposure *above* the unmanaged level, it runs with lower deployment and turnover than volatility-managed and conditional mean–variance alternatives, which makes it more resilient to transaction costs.
- We replicate the nine factors at the individual-stock-holding level (a la DeMiguel et al.); the multifactor portfolio additionally benefits from trade netting, giving it a further transaction-cost edge.

## Code & data

🔒 The full code repository, replication scripts and data pipeline are **private at this stage**. They will be released publicly once the paper is accepted for publication.

In the meantime, please direct enquiries to [Yingdong Mao](https://github.com/yingdongmao).
