# MinMaxEnt-Impute

Code and results for

> Kalathilparmbil Ç, Yenilmez İ. *Minimum–maximum entropy imputation of autoregressive time series:
> closed-form algorithms and a pre-specified, oracle-benchmarked comparison with Kalman smoothing.*
> Computational Statistics (submitted).

The script implements the two MinMaxEnt imputation algorithms (MinMaxEnt-PI and MinMaxEnt-EM),
the Kalman-smoothing comparators, the full Monte Carlo study (Studies A–C), the application to
three benchmark series, and all statistical analyses, tables and figures reported in the paper
and its Online Resource 1.

## Installation

```bash
pip install -r requirements.txt
```

The benchmark series (`Nile`, `treering`, `AirPassengers`) are downloaded from the
Rdatasets collection through `statsmodels`, so an internet connection is needed for the application.

## Reproducing the results

| Command | What it does | Time |
|---|---|---|
| `python minmaxent_impute.py --analysis-only` | Recreates all tables and figures from the replication-level results in `results/raw/` | a few minutes |
| `python minmaxent_impute.py --quick --out quick_test` | Runs the whole pipeline with 10 replications | about 30 minutes |
| `python minmaxent_impute.py --out full_run` | Re-runs the full simulation (100 replications) | several hours |

Options: `--studies A` (selected studies only), `--no-application`, `--jobs N` (parallel jobs).

All random numbers are generated from fixed seeds. Minor numerical differences can arise
with other versions of NumPy, SciPy or statsmodels; the package versions used for the paper are
listed in `requirements.txt`.

## Output

```
results/
├── raw/       replication-level results (one row per series × scenario × method)
├── tables/    summaries (median, IQR), paired tests, ranks, breakdown counts (CSV, XLSX, LaTeX)
├── figures/   all figures (PDF and PNG)
└── logs/      report.txt and config.json
```

## Main figures in the paper

| Figure | File |
|---|---|
| Fig. 1 | `figures/illposed_maxlogdet.pdf` |
| Fig. 2 | `figures/minmaxent_convergence.pdf` |
| Fig. 3 | `figures/equivalence_forest.pdf` |
| Fig. 4 | `figures/heat_dz_ar.pdf`, `figures/heat_dz.pdf` |
| Fig. 5 | `figures/kalman_failures.pdf` |
| Fig. 6 | `figures/runtime_and_mnar_bias.pdf` |

## License

Code: MIT License. Results in `results/`: CC BY 4.0.

## Contact

İsmail Yenilmez, Department of Statistics, Eskişehir Technical University, ismailyenilmez@eskisehir.edu.tr
