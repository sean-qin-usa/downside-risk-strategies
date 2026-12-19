# Options and currency backtests

The biggest difference in the stock-option tests came from the price assumed for each sale. On the monthly strategy, changing the fill from the midpoint to the bid cut the simulated Sharpe ratio from 2.38 to 0.51. A backtest can show both prices. Only an order record could establish which fills were available in practice.

[Annual tables](STRATEGY_TABLES_DISPLAY.html) · [Return and volatility charts](STRATEGY_PNL_VOL_CHARTS.html) · [Backtest code](../../code/strategies) · [Saved results](../../results/strategies)

## Comparing the simulations

The figures below include modeled costs unless noted. The strategies cover different instruments and periods, and their assumptions about leverage and execution differ. The capacity estimates in the original research were preliminary.

| Study | What I tested | What I found |
| --- | --- | --- |
| Seven ETFs | Risk-weighted sales of puts near −0.12 delta on QQQ, TLT, GLD, HYG, FXE, USO and UNG | Combined Sharpe of 2.33. Targeting 10% volatility with leverage produced about 25% annualized growth and a 12% drawdown. |
| Weekly stock options | Puts with 5–15 days left on stocks in the highest tenth by variance risk premium | Sharpe of 3.46 at the midpoint and 2.08 at the bid. The worst month lost 1.4%. |
| Monthly stock options | The same ranking with 20–40 days to expiry | Sharpe of 2.38 at the midpoint and 0.51 at the bid. |
| Index variance | A volatility forecast and a rule for staying out of the market | Sharpe of about 1.0–1.3. Correlation with the individual-stock strategy was 0.15. |
| Emerging-market currencies | A filter that suspends carry exposure in periods of stress | Results improved in the Turkish and Russian samples. The same filter hurt performance in calmer currencies. |
| Stock risk reversals | A short put paired with a long call | Sharpe of 1.31, with substantial exposure to rising stock prices. |

The original estimates placed the liquid ETF strategy in the hundreds of millions of dollars or more and the single-stock strategies in the low millions. I didn't establish executable capacity at those sizes.

## What affected the returns?

**Selection.** Trading every stock produced a Sharpe ratio near one. Restricting the sample to the highest tenth by variance risk premium raised it to roughly two or three, depending on execution. The variance risk premium here measures the difference between option-implied variance and the model's forecast.

**Position size.** Monthly strategy returns had a lag-one correlation of about 0.27. Halving exposure after a losing month reduced drawdown in the historical sample. The result depends on losses continuing to cluster.

**Sitting out periods of stress.** In the Turkish carry test the filtered strategy had a Sharpe ratio of 0.88 overall and 1.41 out of sample, compared with −0.06 out of sample without the filter. The worst daily loss fell from 14.7% to 3.0% in Turkey and from 22.8% to 2.2% in Russia. The broader currency basket didn't show the same benefit.

## What did the risk model add?

I tested the implicit quantile network (IQN) separately from the trading rules. Three results concern risk measurement.

- In the calibration check, the 99% value-at-risk breach rate moved from 1.45% to 0.89%. At 97.5%, realized expected shortfall was 1.214 times the forecast, so the model still understated the severity of losses.
- Between trading days 15 and 60 for new listings, the pooled model's loss was 0.944 times that of an estimate based on each stock's short history. The [listing-age study](../../_github_public) also reports a narrower 15–30 day window.
- Disagreement among models had a correlation of 0.11 with forecast error. I haven't established how much a trading rule based on that signal would earn.

The comparisons above don't isolate an IQN contribution to trading returns. Changing execution, security selection or position size can materially alter the result even with the forecast held fixed.

## Paper records

At the time of this comparison, the weekly and monthly stock strategies generated paper tickets in [forward_signals](../../forward_signals). The ETF, index and currency tests were still historical. The research plan called for tracking the ETF portfolio first, then index variance, with further checks and access to currency forwards needed for the carry study.
