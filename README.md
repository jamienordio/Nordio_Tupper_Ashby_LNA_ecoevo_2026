# Demographic Stochasticity and Evolutionary Predictions

These notebooks accompany *A linear noise approximation for stochastic shifts in eco-evolutionary dynamics* by Jamie Nordio, Dr Paul Tupper, and Dr. Ben Ashby. They examine how demographic stochasticity shifts the evolutionarily singular strategy in a consumer-resource model.

## Running the notebooks

Download or clone the repository. From the repository folder, run the following commands in a Python 3 environment:

```sh
python -m pip install jupyterlab numpy pandas scipy matplotlib numba
python -m jupyterlab
```

Open either notebook, select the Python kernel, and choose **Run → Run All Cells**. Each notebook runs independently, generates its own simulation data, and saves its outputs in `figures/`. Both use random seeds specified near the top. The full simulations can take considerable time.

## Notebooks and outputs

### `01_evolutionary_simulations.ipynb`

Simulates the evolution of consumer trait classes competing for a shared resource. It compares mean trait trajectories under deterministic and stochastic ecological dynamics. Separate single-trait resident simulations estimate the stochastic singular strategy for comparison with the deterministic singular strategy and the linear noise approximation (LNA).

- `cr_mean_trait_omega_comparison.png` shows the mean trait through time at three system sizes (Ω = 250, 500, and 1,000).
- `cr_css_vs_omega.png` and `cr_css_vs_omega.svg` show the singular strategies across system sizes. The violins summarize how the population mean trait varies over the final 60% of each evolutionary run.

### `02_sensitivity_analysis.ipynb`

Samples 2,048 ecological parameter sets by Latin hypercube sampling. For draws with a stable coexistence equilibrium at the deterministic singular strategy, it estimates the stochastic singular strategy from resident simulations. It then compares the simulated shift with the LNA prediction at Ω = 100, 250, 500, and 1,000.

- `sensitivity_direction_2x2.png` compares predicted and simulated shifts from the deterministic strategy, each multiplied by Ω. Each panel shows the same parameter sets. Each point represents one set, and the diagonal marks exact agreement.
- `parameter_draws.csv` and `all_root_attempts.csv` record the sampled parameters, screening outcomes, and root estimates where available.
- `matched_shifts.csv` contains shifts for draws with estimates at all four sizes. `agreement_by_size.csv` summarizes agreement in direction and error in magnitude.
- `numerical_check.csv` compares a subset of estimates with runs using a smaller time step, longer trajectories, and fresh simulation noise.
