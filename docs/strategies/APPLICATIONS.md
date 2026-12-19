# What else can a downside forecast tell us?

Sean Qin · Research note · July 3, 2026

A model can estimate how severe tomorrow's losses might be and still have little to say about which way prices will move. The studies below ask where a forecast of the range of outcomes would be useful on its own. They were proposals at the time of this note. The [backtest catalogue](TRADEABLE_STRATEGIES_CATALOGUE.md) records the separate trading experiments.

[Research directions](../program/RESEARCH_DIRECTIONS_V2.md) · [Data and benchmarks](INSTITUTIONAL_BENCHMARKS_AND_DATA.md) · [Glossary](../paper/GLOSSARY_CHEATSHEET.md)

## Four tests using market data

### Position size

The first test I could run with the existing forecasts was to compare three portfolios holding the same assets. One would keep exposure fixed. A second would scale by volatility, following the approach of Moreira and Muir (2017). A third would scale by expected shortfall or the estimated probability of losing more than a chosen amount.

The quantile forecasts also let me estimate expected log wealth at different position sizes. An additional check would reduce exposure when the networks disagree. That disagreement predicts some forecast error, but its value for sizing needs a separate test.

### Option prices

The model estimates a distribution of realized returns, often called P. Option prices imply a risk-neutral distribution, Q. I wanted to compare their widths at the same maturity, then compare the model's asymmetry with a 25-delta risk reversal. Two distributions can have similar variances and still assign very different weight to large losses.

This comparison needs historical implied volatilities and risk reversals. The [data plan](INSTITUTIONAL_BENCHMARKS_AND_DATA.md) lists the Bloomberg series. A price difference alone doesn't establish a profitable trade after costs.

### Differences across stocks

The proposed 138-stock study would rank firms each day by forecast downside risk or skewness, then compare returns across groups. The pooled model can include recent listings with little price history. The question is whether those firms change the result. The work of Bali, Cakici and Whitelaw on lottery-like stocks provides a starting point.

### Timing large losses

A simpler comparison would reduce exposure whenever the estimated probability of a severe loss crosses a threshold. I'd use this as a baseline for the sizing experiment. A forecast can identify a risky period without predicting the date of a crash.

## Uses outside a trading strategy

| Setting | Question to test |
| --- | --- |
| Margin and collateral | Can one pooled model estimate plausible losses on a newly listed instrument? |
| Stress testing | How do joint loss scenarios change with current market conditions? A model of dependence is needed alongside the individual forecasts. |
| Market making | How much inventory risk might accumulate before the next opportunity to trade? |
| Insurance | Can a conditional severity distribution improve estimates for large claims? The Gibbs-VaR work of Syring, Hong and Martin is relevant here. |
| Macroeconomics | Can a pooled model estimate weak GDP growth across countries? Adrian, Boyarchenko and Giannone's *Vulnerable Growth* (2019) provides a quantile-regression benchmark. |
| Energy | How well do the forecasts capture unusually high electricity demand or prices across seasons? [GEFCom](../../competitions/gefcom2014/PUT_FILES_HERE.txt) supplies a common test. |

## How I'd evaluate the results

For distribution forecasts I'd report coverage, pinball loss and the continuous ranked probability score. For portfolios I'd measure turnover, transaction costs, drawdowns, Sharpe ratios and certainty-equivalent returns on the same dates. Searching over many rules increases the chance of finding a good historical result by accident. I would reserve a final sample before comparing rules and report how many alternatives I tried.
