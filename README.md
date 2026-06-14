# Timing the Downside: Managed Portfolios as Cost-Sensitive Classification

Public companion to the working paper

> **Mao, Y., Zhao, F., and Tang, X.** *Timing the Downside: Managed Portfolios as Cost-Sensitive Classification.*  Working paper.

## What the paper does

We re-frame the volatility-managed-portfolio literature as a **cost-sensitive classification problem**. Whereas existing work treats volatility as the *quantity* of risk to be scaled away, we treat it as a **state variable** (ICAPM-style) that predicts the *probability of a downside*. The threshold between "downside state" and "no action" is set by the relative cost of holding through a downturn vs. cutting before a rally --- estimated in real time from the forecast conditional tails and valued through the investor's utility, so it reflects both predictable tail asymmetry and risk aversion.

The paper unfolds in three layers:

1. Conditioning on the predicted downside state, even a simple half-position step-down beats buy-and-hold.
2. Scaling the step-down by the predicted *probability* of a downside improves performance further.
3. A skill-weighted multifactor portfolio (in the spirit of DeMiguel et al., 2024) improves performance further still. The investor faces Bayesian model uncertainty but **learns from the market**.

We replicate the nine factors at the individual-stock-holding level (a la DeMiguel et al.); the multifactor portfolio additionally benefits from trade netting, giving it a transaction-cost edge.

## Code & data

🔒 The full code repository, replication scripts and data pipeline are **private at this stage**. They will be released publicly once the paper is accepted for publication.

In the meantime, please direct enquiries to [Yingdong Mao](https://github.com/yingdongmao).
