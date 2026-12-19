# Proposed tests from the July research memo

These four jobs correspond to section 9 of the [July 20 memo](../docs/program/JIANG_MEMO_2026-07-20.md). When I prepared the queue on July 21, 2026, I hadn't run the scripts against the source data.

Before running a job, compare the columns in your export with the assumptions in its `VERIFY BEFORE RUN` block. Each job is designed to write a JSON result and print a summary.

| Test | Input | Original host |
| --- | --- | --- |
| [Score VaR and expected shortfall together](next_fz_scoring.py) | Per-observation forecasts from the FRTB benchmark | ai2 |
| [Compare pinball, tail pinball, CRPS and FZ losses in the Gibbs posterior](next_gibbs_loss_ablation.py) | GARCH-standardized residuals in CSV format | ai2 or local host |
| [Check whether consecutive breaches cluster in credit and freight](next_indep_repair.py) | Dated forecasts and returns for investment-grade spreads and the Baltic Dry Index | Bloomberg workstation |
| [Test a leverage statistic for recovering correlation in volatility models](next_roughvol_leverage.py) | Heston and rough-volatility calibration code | ai2 with GPU |

The [data requests](../docs/strategies/DATA_NEEDS.md) cover the 2000–2024 CRSP history for the stress tests and OptionMetrics spreads.
