# Estimating risk for a newly listed stock

A stock with 15 days of trading history has very few observations in its lower tail. I tested whether a model trained on other companies could give a better estimate of that stock's downside risk.

On held-out CRSP stocks, the pooled forecast reduced pinball loss by about 6.4% between trading days 15 and 30 compared with the stock's own empirical quantile. For mature stocks the difference was about 2.6%. Gradually shifting more weight to the stock's own history as it aged didn't improve on the pooled estimate.

[Training and evaluation code](code) · [Results by listing age](results) · [Related research](../README.md)

This study uses gradient boosting and implicit quantile networks. I worked on it with Prof. Wenxin Jiang at Northwestern University.
