# Semiparametric Value-at-Risk and Expected Shortfall with a Real-Time Misspecification Score

Sean Qin, Northwestern University · With guidance from Prof. Wenxin Jiang

[Read this draft](paper_A_ssrn.pdf) · [Appendix](paper_A_ssrn_online_appendix.pdf) · [Review files](submission_README.md)

This draft asks when a more flexible forecast improves on GARCH-t. It uses recent volatility-adjusted returns to identify stocks for which the usual assumptions about extreme losses may be unreliable.

For the later analysis of how volatility responds to shocks, see the [revised paper and replication files](https://github.com/sean-qin-usa/downside-risk-paper). Table numbers and results can differ across drafts.

## Following a result back to the code

The [working repository](../../README.md) pairs the estimates in this draft with their [scripts](../../code/paper) and [saved output](../../results/paper). The original CRSP and Bloomberg data require separate access.

The earlier [listing-age study](../../_github_public) asks a related question about stocks with very short histories. Its pooled forecast lowered pinball loss by about 6.4% for stocks with 15–30 trading days of history and 2.6% for mature stocks.
