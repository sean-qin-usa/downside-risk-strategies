# Did more training close the gap with GARCH-t?

On July 16, 2026, I reran the implicit quantile network with five models and 70 training epochs. I compared both forecasts on the same 102,391 observations.

GARCH-t still had lower pinball loss at every horizon. The ratio of IQN loss to GARCH-t loss ranged from 1.036 to 1.050. The pooled ratio was 1.043, with a Diebold–Mariano statistic of +26 for the difference.

The larger ensemble and longer training closed roughly 15–20% of the earlier gap. The separate tail and calibration adjustment in [the backtest notes](PQ_TRADE_BACKTEST.md) closed about half. Neither change reversed the ranking for daily single-stock quantiles.
