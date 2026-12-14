# Predicting evolutionary shifts driven by demographic stochasticity

Companion code for the manuscript by Jamie Nordio, Paul Tupper, and Ben Ashby.

How do random births and deaths change the consumption rate favoured by natural selection? These notebooks use a consumer–resource model to compare shifts in the evolutionary singular strategy predicted by the linear noise approximation (LNA) with shifts estimated from stochastic resident simulations. Both are measured relative to the deterministic singular strategy.

## Running the notebooks

Clone or download the repository and run these commands from its root folder. We tested the notebooks with Python 3.12.

```sh
python -m pip install jupyterlab numpy pandas scipy matplotlib numba
python -m jupyterlab
```

Open any notebook, select the Python kernel and choose **Run → Run All Cells**. Each notebook runs independently. Simulation settings and random seeds appear near the top.

**The first run can take considerable time, especially for notebook 03.** By default, `USE_CACHE = False` and, in notebook 03, `USE_SAVED_RESULTS = False`. These settings run the simulations from scratch and save the results to disk.

## Reusing your results

**After your first run, set `USE_CACHE = True` and save the notebook.** Leaving it set to `False` repeats the simulations and can overwrite earlier results. If the data are still in memory, you can adjust a figure by rerunning just the plotting cells.

| Task | `USE_CACHE` | `USE_SAVED_RESULTS` |
|---|---|---|
| Reuse saved trajectories and root estimates in 01 or 02 | `True` | — |
| Resume or reuse your own sweep in 03 | `True` | `False` |
| Load completed CSV tables in 03 after the steps below | `True` | `True` |

Notebooks 01 and 02 share `figures/simulation_cache/`. Notebook 03 saves individual root estimates in `root_cache/` inside the sweep folder. With caching enabled, the notebooks reuse matching results and calculate any missing ones.

### Loading a completed sweep from CSV files

With the manuscript settings, notebook 03 writes new results to `recomputed/figures/sensitivity/n2048_seed20261130_paths24/`. To load the tables directly on subsequent runs, follow these steps.

1. Create `figures/sensitivity/n2048_seed20261130_paths24/` in the repository folder if needed.
2. Copy `parameter_draws.csv`, `all_root_attempts.csv` and `numerical_check.csv` from the sweep folder into this directory. Back up any existing files you want to keep.
3. Set `USE_SAVED_RESULTS = True`, save the notebook, restart the kernel and run all cells. Notebook 03 recalculates the LNA predictions, rebuilds Table S4 and saves Figure 4 in `replots/`.

CSV mode bypasses the cache. For custom simulation settings, leave `USE_SAVED_RESULTS = False` and reuse your estimates with `USE_CACHE = True`.

## Notebooks and outputs

All figures are saved in PNG and PDF formats. Notebooks 01 and 02 write to `figures/`. A fresh run of notebook 03 saves its figures and tables in the sweep folder described above.

### [01_evolutionary_simulations.ipynb](01_evolutionary_simulations.ipynb)

- **Figure 1** (`Figure_1_evolutionary_simulations`) compares mean trait trajectories under deterministic and stochastic ecological dynamics for two parameter sets at Ω = 250, 500 and 1,000.
- **Figure 2** (`Figure_2_shift_vs_system_size`) compares predicted and simulated shifts across 43 system sizes from 100 to 20,000. Each violin summarises the population mean trait over the final 60% of one stochastic evolutionary simulation.
- `system_size_estimates.csv` and `evolution_by_system_size.csv` contain the singular strategy estimates and trajectory summaries.

### [02_mortality_curvature_kappa_010.ipynb](02_mortality_curvature_kappa_010.ipynb)

**Figure 3** (`Figure_3_shift_vs_gradient_slope`) shows how the shift depends on the slope of the deterministic selection gradient at Ω = 250 and 1,000. Varying the mortality curvature parameter κ changes this slope while preserving the deterministic singular strategy.

The curves use 11 values of κ from −0.10 to 0.10. The violins show simulations at κ = −0.10, 0 and 0.10. The notebook saves the estimates in `slope_estimates.csv` and trajectory summaries in `evolution_by_slope.csv`.

### [03_sensitivity_analysis.ipynb](03_sensitivity_analysis.ipynb)

The notebook draws 2,048 ecological parameter sets using Latin hypercube sampling, screens for stable coexistence and compares shifts at Ω = 100, 250, 500 and 1,000.

**Figure 4** (`sensitivity_direction_2x2`) plots the LNA shift on the horizontal axis and the simulated shift on the vertical axis, both multiplied by Ω. The diagonal marks exact agreement. Points in the upper-right and lower-left quadrants agree in direction.

Both axes span −10 to 10 by default. Set `AXIS_LIMIT = None` to show the full range. **Table S4 includes all 1,710 matched parameter sets in the manuscript analysis, regardless of the plot limits.**

| File | Contents |
|---|---|
| `parameter_draws.csv` | Sampled parameters and ecological screening results |
| `all_root_attempts.csv` | Root estimates, uncertainty, retained path counts and search outcomes |
| `matched_shifts.csv` | Shifts for parameter sets with estimates at all four system sizes |
| `agreement_by_size.csv` | Directional agreement and median absolute error for Table S4 |
| `numerical_check.csv` | Results from a smaller time step, longer trajectories and fresh random increments |

## Numerical methods

All three notebooks use the same LNA correction (Eq. 37) and stochastic singular strategy estimator (Section S2.5). The estimator finds the zero of the mutant growth gradient averaged over resident trajectories (Eq. S49). It first tries all 24 trajectories and, if necessary, uses a fixed subset of at least 11 complete trajectories. The Monte Carlo standard error uses the retained count (Eq. S52).

For a fresh run, `PRECOMPUTE_NOISE = True` uses about 3 GB of memory for shared Gaussian random numbers. Set it to `False` to generate them one trajectory at a time. This uses less memory and takes longer.
