````markdown
# Bayesian Estimation of Ruin Probabilities in the Dual Risk Model

This repository contains code and supporting material for the bachelor's thesis:

**Bayesian Estimation of Ruin Probabilities in the Dual Risk Model**  
*Accounting for Parameter Uncertainty and Gain-Size Misspecification*  
Hampus Beijer and Thai Pham, Linköping University, 2026.

The purpose of this repository is to make the computational part of the thesis transparent and reproducible. The thesis studies Bayesian estimation of ultimate ruin probabilities in the continuous-time dual risk model using simulated data.

## Repository structure

```text
bachelor-thesis/
├── R/                 # R scripts used for simulation, estimation, and figures
├── R/utils/           # Helper functions used by the main scripts
├── data/              # Simulated data used in the thesis
│   ├── raw/           # Raw simulated output, if saved
│   └── processed/     # Processed data used for tables and figures
├── figures/           # Figures generated from the R scripts
├── results/           # Numerical results, tables, posterior summaries, etc.
├── docs/              # Extra documentation or notes
└── README.md          # Repository overview and reproduction instructions
````

## Suggested workflow

The code should be organised so that the thesis results can be reproduced in a clear order. A recommended script structure is:

```text
R/
├── 00_setup.R
├── 01_simulate_dual_risk_paths.R
├── 02_baseline_exponential_model.R
├── 03_prior_sensitivity_analysis.R
├── 04_lognormal_misspecification.R
├── 05_generate_figures_and_tables.R
└── utils/
    ├── dual_risk_functions.R
    ├── posterior_functions.R
    └── plotting_functions.R
```

A reader should be able to run the scripts in numerical order to reproduce the simulations, posterior calculations, sensitivity analysis, misspecification experiment, figures, and tables.

## Required R packages

The following packages are expected to be useful for reproducing the analysis:

```r
install.packages(c(
  "tidyverse",
  "ggplot2",
  "dplyr",
  "tidyr",
  "purrr",
  "readr",
  "tibble",
  "scales"
))
```

If additional packages are used in the final scripts, they should be listed here.

## Reproducing the analysis

After cloning the repository, open R or RStudio in the repository root and run:

```r
source("R/00_setup.R")
source("R/01_simulate_dual_risk_paths.R")
source("R/02_baseline_exponential_model.R")
source("R/03_prior_sensitivity_analysis.R")
source("R/04_lognormal_misspecification.R")
source("R/05_generate_figures_and_tables.R")
```

The scripts should save generated figures to `figures/` and numerical summaries to `results/`.

## Notes on data

The thesis is based on simulated data. If random simulation is used, the random seed should be set in `R/00_setup.R` so that the results can be reproduced.

Suggested example:

```r
set.seed(2026)
```

No confidential company data should be uploaded to this repository.

## Citation

If this repository is referenced, please cite the associated bachelor's thesis:

Beijer, H. and Pham, T. (2026). *Bayesian Estimation of Ruin Probabilities in the Dual Risk Model: Accounting for Parameter Uncertainty and Gain-Size Misspecification*. Bachelor’s thesis, Linköping University.

```
```
