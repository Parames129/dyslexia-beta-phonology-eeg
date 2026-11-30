# Periodic beta power and phonological awareness in dyslexia: analysis code

Analysis code for the manuscript

> **Periodic beta power covaries with phonological awareness despite chance-level EEG classification of dyslexia: a reanalysis of 119 young adults** (under review).

The notebooks reanalyse the open task-EEG dataset of Glica et al. (eLife, 2025) and reproduce every number, table and figure in the paper:

1. a subject-level **classification benchmark** (84 feature-based configurations with repeated nested cross-validation, full-pipeline permutation tests, equivalence testing and a power analysis, plus an EEGNet/ShallowConvNet baseline);
2. **dimensional analyses** relating periodic and aperiodic spectral features to phonological awareness, reading, rapid naming and reading history (pre-specified hypotheses, exploratory correlations, out-of-sample prediction);
3. **robustness and specificity checks** of the beta–phonology association.

No data are included in this repository.

## Data

The data are openly available from the original authors on the Open Science Framework: **https://doi.org/10.17605/OSF.IO/4E7PS**.

Download the task-EEG files (EEGLAB `fmrs_XXX.set` / `.fdt`) and the behavioural spreadsheet `dataset_neural_noise.xlsx`, and arrange them as follows:

```
data/
└── Polish/
    ├── dataset_neural_noise.xlsx
    ├── control/      fmrs_XXX.set + fmrs_XXX.fdt   (group = 0 in the spreadsheet)
    └── dys/          fmrs_XXX.set + fmrs_XXX.fdt   (group = 1 in the spreadsheet)
```

Notebook 01 checks that the folder labels agree with the `group` column of the spreadsheet.

Please cite the original study and dataset when using these data:

- Glica A, Wasilewska K, Jurkowska J, Żygierewicz J, Kossowski B, Jednoróg K. Reevaluating the neural noise in dyslexia using biomarkers from electroencephalography and high-resolution magnetic resonance spectroscopy. *eLife*. 2025;13:RP99920. https://doi.org/10.7554/eLife.99920
- Glica A, Wasilewska K. Neural Noise [dataset]. Open Science Framework; 2024. https://doi.org/10.17605/OSF.IO/4E7PS

## Installation

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

For GPU training in notebook 00, install the PyTorch build that matches your CUDA version (see https://pytorch.org). The source-space analysis downloads the FreeSurfer `fsaverage` template through MNE-Python on first use, so it needs an internet connection.

## Running the analyses

Open Jupyter from the `notebooks/` folder and run the notebooks in order. All paths are relative and defined in the first code cell of each notebook.

| Notebook | What it does | Main outputs (`outputs/…`) | Approx. run time* |
|---|---|---|---|
| `00_preprocessing_and_deep_learning.ipynb` | Preprocessing into 2-s windows (cached for all later notebooks); EEGNet/ShallowConvNet baseline in sensor and template source space | `00_preprocessing/cache/`, `polish_preproc_log.csv`, `common_channels.json`, `results_within.csv` | preprocessing ~20 min; deep learning several hours (GPU) |
| `01_classification_benchmark.ipynb` | Spectral features (band power, specparam, periodic power, Riemannian); validation against the authors' parameters; group statistics; nested-CV classification; permutation, TOST, power analysis | `01_benchmark/features_*.csv`, `classification_results.csv`, `permutation_chance_bands.csv`, `power_analysis.csv`, `forest_chance_band.png` | ~2 h + permutations (set `N_PERM = 200` for a first pass) |
| `02_dimensional_analysis.ipynb` | Pre-specified hypotheses H1–H3, exploratory correlations, nested-CV prediction of reading-related scores | `02_dimensional/hypotheses_H1_H2.csv`, `mediation_H3.csv`, `exploratory_correlations.csv`, `prediction_*.csv`, `hypotheses_scatter.png`, `heatmap_MEAN_Z_phonology.png` | ~2 h + permutations |
| `03_beta_robustness.ipynb` | Muscle/aperiodic covariates, replication with the authors' parameters (rest and task), specificity, subtests, sensitivity, mediation direction, regional comparison | `03_robustness/check*.csv`, `check4_subtests.png` | < 5 min |

\*On a 6-core CPU with an NVIDIA RTX 2080 Ti. Each notebook caches its results and skips work that is already done when re-run. `QUICK_MODE = True` in notebook 00 runs a small configuration for testing.

### Where each result in the paper comes from

| Paper | Source |
|---|---|
| Participant characteristics table | notebook 02, section 1 |
| Classification table and Figure 1 (forest plot) | notebook 01, sections 6 and 9; deep-learning rows from notebook 00 |
| Group statistics | notebook 01, section 4 (`group_stats_roi.csv`) |
| Pre-specified hypotheses table and Figure 2 | notebook 02, sections 2 and 4 |
| Exploratory correlations and Figure 3 | notebook 02, section 3 |
| Out-of-sample prediction | notebook 02, section 5 |
| Robustness table and Figure 4 | notebook 03 |

## Reproducibility notes

- All random seeds are fixed (`SEED = 42` for feature-based models; seed per fold for deep learning). Permutation p-values and deep-learning results can vary slightly across hardware and library versions.
- The feature-based analyses use nested cross-validation with subject-level splits throughout; no participant contributes to both training and test folds.
- The deep-learning baseline uses fixed hyperparameters (no nested tuning) and is reported as a comparison, not an optimised benchmark.

## Licence

Code: MIT licence (see `LICENSE`). The data are not redistributed here and remain subject to the terms of the original OSF repository.

## Citation

Citation details will be added on publication.
