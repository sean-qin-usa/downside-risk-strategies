# A guide to the downside-risk research

Suppose the model puts tomorrow's fifth percentile return at −3%. It estimates a 5% chance of a loss larger than 3%. The [paper](../../paper/jfec/paper_A_ssrn.pdf) asks how well forecasts like this one hold up. The [strategy tests](../strategies/TRADEABLE_STRATEGIES_CATALOGUE.md) ask a separate question about the prices available for taking that risk.

## Reading a forecast

| Symbol | Meaning here |
| --- | --- |
| τ (tau) | The probability level. At τ = 0.05, the example forecast is −3%. |
| p05, p50, p95 | The fifth percentile, median and 95th percentile of predicted returns. |
| h | The forecast horizon in trading days. The studies use 5, 10, 21, 42 and 63 days, among others. |
| σ (sigma) | Volatility, usually expressed as an annualized standard deviation. |
| √h | A simple baseline multiplies one-day volatility by the square root of the number of days. |
| η (eta) | How strongly the Gibbs weights respond to differences in accumulated forecast loss. |
| K | The strike price in an option contract, or the number of models in an ensemble. |
| S | The current price of the underlying stock or ETF. |
| δ (delta) | Approximate change in the option price for a one-unit rise in the underlying price, holding other inputs fixed. A put with delta −0.12 would initially lose about 12 cents for a $1 rise. |
| DTE | Days to expiration. The weekly study uses 5–15 days and the monthly study uses 20–40. |
| bp | A basis point is 0.01 percentage points. A return of 46 bp is 0.46%. |

**Value-at-risk (VaR)** sets a loss threshold. In the example, one-day 95% VaR is 3% when losses are expressed as positive numbers. **Expected shortfall (ES)** asks how large losses average in the worst 5% of outcomes.

**Coverage** counts how often losses cross the threshold. A calibrated fifth percentile should have roughly five breaches per hundred forecasts over a long sample. A good overall rate can still hide clusters of breaches.

## Comparing models

| Method | What it estimates |
| --- | --- |
| GARCH | Updates volatility using past shocks and volatility. GJR-GARCH and EGARCH can respond differently to positive and negative returns. The suffix *t* indicates Student-t errors. |
| Implicit quantile network (IQN) | Takes a probability level and features as inputs and predicts the corresponding return quantile. |
| Amortized model | Learns one relationship across stocks so that even a newly listed company can draw on other firms' histories. |
| Extreme value theory (EVT) | Models rare outcomes beyond a threshold. These experiments use a generalized Pareto distribution (GPD) for the tail. |
| Adaptive conformal inference (ACI) | Adjusts forecasts using recent errors to bring the breach frequency closer to its target. |
| Gibbs model averaging | Gives each model weight proportional to `exp(−η × cumulative loss)`. Larger η puts more weight on the best-performing models. The analogy with the Gibbs distribution in physics treats loss as energy and 1/η as temperature. |

### Forecast scores and tests

**Pinball loss** scores a quantile. For a low return quantile, a return far below the forecast carries a heavier penalty than an equally distant return above it. The **continuous ranked probability score (CRPS)** combines quantile scores across the distribution. **FZ0** scores VaR and expected shortfall together. Lower values are better for all three.

A **Diebold–Mariano test** compares average losses on matching observations. A **model confidence set** retains the models the procedure cannot rule out at a chosen significance level. A **random-portfolio test** asks how often random portfolios built under the same constraints do as well as a proposed rule.

**In-sample** observations inform development. **Out-of-sample** observations are set aside for evaluation. In a **walk-forward** run, a model fits on the available past and forecasts the next block. A later revision to a historical input can still introduce **look-ahead bias**. For example, a month-end VIX value cannot inform a decision at the start of that month. An earlier VIX filter was withdrawn for that reason.

## Reading option quotes

A **put** gives its holder the right to sell at the strike. A **call** gives the right to buy. The buyer pays a **premium**. An assigned seller of a physically settled put must buy the underlying at the strike. A cash-secured position sets aside enough cash for that purchase.

A put is **out of the money** when the strike is below spot, **at the money** near spot and **in the money** when the strike exceeds spot. The inequalities reverse for calls. A positive exercise value may still fall short of the premium paid.

The **bid** is the highest displayed buying price and the **ask** is the lowest selling price. The difference is the **spread**. A midpoint simulation assumes a fill halfway between them. The bid simulation assumes the seller accepts the quoted bid. Actual fills can differ from either assumption.

**Expiration** is when the option ends. **Settlement** determines what changes hands. A **roll** closes a position and opens one with a later expiration.

## Volatility and the price of risk

**Realized volatility** measures past variation in returns. **Implied volatility** is the volatility input that makes an option pricing model match the observed price. Variation across strikes is called **skew** and variation across maturities is the **term structure**. VIX and VIX3M refer to roughly 30-day and three-month horizons.

The **physical distribution (P)** describes outcomes estimated from data. The **risk-neutral distribution (Q)** reflects how markets price those outcomes. The **variance risk premium (VRP)** compares implied variance with expected realized variance. Some working notes use the simpler difference between implied and historical volatility as a proxy. Check the units before comparing results.

A **variance swap** settles against the difference between realized variance and a fixed strike. The stock-option studies instead sell puts, so the result also depends on stock direction, strike and execution.

## Reading a backtest

| Term | Interpretation |
| --- | --- |
| Sharpe ratio | Average excess return divided by its standard deviation, usually annualized. |
| Drawdown | The decline from a previous peak. Maximum drawdown measures the largest such decline. |
| Alpha | The intercept from a return regression. Its meaning depends on the risk factors included. |
| Capacity | An estimate of how much can be traded before execution costs materially change the result. |
| Sleeve | One component of a portfolio, such as the gold ETF position. |
| Cross-sectional selection | Ranking stocks at the same point in time. The top-10% VRP rule keeps the highest tenth. |
| 0.5× exposure | In the monthly experiment, the strategy halves position size after a losing month. |
| raw9, K=3, K=5 | Nine input features and ensembles of three or five networks. |

One historical correction matters when reading the older notes. The reported 38% IQN improvement used mismatched observations. On matched rows, GARCH-t had roughly 5% lower loss in that comparison. See the [retraining result](../strategies/pq-trade-backtest.md).

A forecast can get the frequency of large losses roughly right while saying little about which day a crash will occur. The stock-option simulations also depend on the period tested. Even random portfolios looked strong in 2021–25, which makes that period a weak basis for extrapolating future returns.
