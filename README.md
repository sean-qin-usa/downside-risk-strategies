# Forecasting large losses in individual stocks

How much can we learn about a stock's downside risk from other stocks? I started with newly listed companies. After three weeks of trading, a stock has barely enough history to describe an ordinary day, let alone a one-in-a-hundred loss.

This is my working repository for those experiments, the paper that grew out of them and a separate set of options backtests. For the revised paper and its replication files, go to [downside-risk-paper](https://github.com/sean-qin-usa/downside-risk-paper).

## Two forecasting problems

**A short trading history.** I trained one quantile model across stocks and tested it on companies excluded from training. Between listing days 15 and 30, pooling reduced pinball loss by about 6.4% compared with using the stock's own empirical quantile. The difference narrowed to about 2.6% for mature stocks. A simple blend that gave the individual history more weight with age didn't improve the forecasts.

[Model code](code/amortization) · [Results by listing age](results/amortization)

**A large move in an established stock.** In the paper, I compared a pooled model with GARCH-t on 200 stocks. The biggest improvement came after unusually large returns. In the highest tenth of the risk score, the pooled model reduced quantile loss by about 3%. When I capped the effect of a single shock on the GARCH volatility forecast, the difference fell to roughly 0.3–0.5% in these experiments. The volatility estimate explained much of what first looked like a difference in tail shape.

[Working paper](paper/jfec/paper_A_ssrn.pdf) · [Appendix](paper/jfec/paper_A_ssrn_online_appendix.pdf) · [September revision notes](docs/paper/CHANGE_LEDGER_R34.md)

## Try the synthetic example

From the repository root, run the following commands. The [example](code/paper/toy_example.py) simulates returns and compares estimated loss thresholds with known ones. It runs without a market data subscription.

```bash
python -m pip install numpy pandas scipy
python code/paper/toy_example.py
```

The historical runs use licensed CRSP and Bloomberg data. The raw returns are excluded. [Data scripts](code/data) document the pulls. Check the job's input path before running it. Most jobs read `GBC_PROJ` or `GBC_PROJECT_DIR` and otherwise use a local Windows directory.

<details>
<summary>Find the script and output for a table in the working paper</summary>

| Script | Result file | Used for |
|---|---|---|
| [frtb_table_canonical.py](code/paper/frtb_table_canonical.py) | [frtb_table_results.json](results/paper/frtb_table_results.json) | The twelve-level FRTB battery with exact tail-integral ES (Table 3) |
| [job_composite.py](code/paper/job_composite.py) | [composite_holdout_results.json](results/paper/composite_holdout_results.json) | The score frontier on the 200-name panel (Table 1) |
| [job_fz_fullpanel.py](code/paper/job_fz_fullpanel.py) | [fz_fullpanel_results.json](results/paper/fz_fullpanel_results.json) | Full-panel FZ0 joint loss (Figure 2) |
| [job_fz_strict_calibration.py](code/paper/job_fz_strict_calibration.py) | [fz_strict_calibration_results.json](results/paper/fz_strict_calibration_results.json) | Strict-split conformal and FZ audit with the matched-information GARCH control |
| [frtb_stress_exact.py](code/paper/frtb_stress_exact.py), [job_stress_dm.py](code/paper/job_stress_dm.py) | [stress_es_results.json](results/paper/stress_es_results.json) | Ten-day sections in both eras with the boundary purge |
| [job_wrds_holdout.py](code/paper/job_wrds_holdout.py) | [holdout_frontier_results.json](results/paper/holdout_frontier_results.json) | The 2000 to 2013 holdout under the frozen specification (Figure 1) |
| [job_pit_universe.py](code/paper/job_pit_universe.py) | [pit_universe_results.json](results/paper/pit_universe_results.json) | Point-in-time universe with delisting returns |
| [job_calendar_split.py](code/paper/job_calendar_split.py), [job_walkforward.py](code/paper/job_walkforward.py) | [calendar_split_results.json](results/paper/calendar_split_results.json), [walkforward_results.json](results/paper/walkforward_results.json) | Calendar splits and the annual-refit walk-forward |
| [job_nurel.py](code/paper/job_nurel.py), [job_mechanism.py](code/paper/job_mechanism.py) | [nurel_results.json](results/paper/nurel_results.json), [mechanism_results.json](results/paper/mechanism_results.json) | The nu-relative score and the Fama-MacBeth mechanism test |
| [job_coherent.py](code/paper/job_coherent.py) | [coherent_results.json](results/paper/coherent_results.json) | Monotonized curve audit and ES as the integral of the same curve |
| [job_frontier_robust.py](code/paper/job_frontier_robust.py) | [frontier_robust_results.json](results/paper/frontier_robust_results.json) | The jump-robust GARCH decomposition of the top-decile edge (Section 4): the frontier rebuilt on a bounded-news filter at three- and four-sigma caps |
| [job_scaleshape_canonical.py](code/paper/job_scaleshape_canonical.py) | [scaleshape_canonical_results.json](results/paper/scaleshape_canonical_results.json) | Realized-variance scale decomposition on large caps |
| [job_pzc_taylor.py](code/paper/job_pzc_taylor.py) | [pzc_taylor_results.json](results/paper/pzc_taylor_results.json) | GAS-FZ and ES-CAViaR benchmarks |
| [job_perasset_v2.py](code/paper/job_perasset_v2.py) | [perasset_v2_results.json](results/paper/perasset_v2_results.json) | Per-asset exception tests at 99% and 97.5% |
| [job_garch_evt.py](code/paper/job_garch_evt.py), [job_holdout_garch_evt.py](code/paper/job_holdout_garch_evt.py) | [garch_evt_results.json](results/paper/garch_evt_results.json), [holdout_garch_evt_results.json](results/paper/holdout_garch_evt_results.json) | McNeil-Frey GARCH-EVT on the same rows, design era and holdout |
| [job_bench_all.py](code/paper/job_bench_all.py) | [bench_all_results.json](results/paper/bench_all_results.json) | Every benchmark on the same rows: pinball frontier, FZ0, CPA, DQ, Murphy, model confidence sets (online appendix Tables OA.10 to OA.12) |
| [job_walkforward_hybrid.py](code/paper/job_walkforward_hybrid.py) | [walkforward_hybrid_results.json](results/paper/walkforward_hybrid_results.json) | Residual-hybrid annual refit |
| [job_tenday_diag.py](code/paper/job_tenday_diag.py) | [tenday_diag_results.json](results/paper/tenday_diag_results.json) | Ten-day extension against iterated GARCH-t, simulated GARCH-t paths and bootstrapped filtered paths, both eras, with the variance term-structure ratio and coverage by year |
| [job_composite_profiles.py](code/paper/job_composite_profiles.py) | [composite_profiles_results.json](results/paper/composite_profiles_results.json) | Table 1 rerun with the full decile profile of each signal (Online Appendix Figure OA.6) |
| [job_feature_ablation.py](code/paper/job_feature_ablation.py) | [feature_ablation_results.json](results/paper/feature_ablation_results.json) | Table 1 learner retrained without the residual-dispersion features and with the GARCH scale alone; decile profiles under each |
| [job_arcd_bench.py](code/paper/job_arcd_bench.py) | [arcd_bench_results.json](results/paper/arcd_bench_results.json) | State-adaptive parametric benchmark: GARCH-t with a time-varying degrees-of-freedom law fitted per name, scored on the Table 1 rows |
| [job_frtb200.py](code/paper/job_frtb200.py) | [frtb_table_200_results.json](results/paper/frtb_table_200_results.json) | The Table 3 FRTB battery rerun on the 200-name panel of Table 1 |

To regenerate the comparison tables, see [make_tables_garch_evt.py](code/paper/make_tables_garch_evt.py) and [make_tables_bench_all.py](code/paper/make_tables_bench_all.py). Jobs typically write JSON to the project directory. I filed the saved outputs under [results/paper](results/paper).

</details>

## Other work in this repository

| Topic | Where to start |
| --- | --- |
| Options research | [Strategy catalogue](docs/strategies/TRADEABLE_STRATEGIES_CATALOGUE.md), [backtests](code/strategies) and [saved results](results/strategies) |
| Paper trading | [Daily jobs](live_paper), [signal records](forward_signals) and [option-chain archive](live_paper/CHAIN_ARCHIVE_README.md) |
| Gibbs posteriors and calibration | [Simulation code](code/gbc) and [results](results/gbc) |
| Earlier manuscripts | [Drafts](paper), [journal files](paper/jfec) and [research notes](docs/program) |
| Batch runs | [Queued jobs](next_jobs), [runner scripts](tools) and [logs](logs) |
| Forecasting competitions | [M5 and GEFCom inputs](competitions) |
