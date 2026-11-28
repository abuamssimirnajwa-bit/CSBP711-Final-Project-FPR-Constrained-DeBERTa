# Reducing Over-Defense in Email Prompt-Injection Detection

This repository contains the reproducible notebooks, selected results, and figures for the CSBP711 Advanced Artificial Intelligence course project.

## Research question

Can an external-clean false-positive-rate (FPR) constraint reduce over-defense on unseen clean email while preserving attack recall, compared with standard DeBERTa-v3-base?

## Main result

On 249 independent SpamAssassin hard_ham clean emails, the external FPR decreased from 52.6% (131/249) for Standard DeBERTa to 43.0% (107/249) for FPR-Constrained DeBERTa. The absolute reduction was 9.64 percentage points (McNemar p = 0.00027; bootstrap 95% CI: 4.82-14.46 pp). Development attack recall remained 100%.

## Repository structure

```text
.
├── data/                 # Small BIPIA-derived train/test CSV files
├── figures/              # Figures used in the report and presentation
├── notebooks/            # Colab notebooks, ordered by experiment stage
└── results/              # Selected final result tables and protocol outputs
```

## Recommended notebook order

1. `01_project_setup_and_protocol.ipynb` - project setup and development protocol.
2. `06_llmail_external_data_audit.ipynb` - LLMail clean-email audit.
3. `09_pairwise_fpr_constrained_deberta.ipynb` - development of the external-clean constrained approach.
4. `10_spamassassin_final_clean_audit.ipynb` - external clean-email audit.
5. `11_final_spamassassin_evaluation.ipynb` - final external evaluation archive.
6. `12_pairwise_ablation_development.ipynb` - ablation comparing FPR-only with pairwise-plus-FPR.
7. `12_fpr_only_training_time_benchmark.ipynb` - FPR-only training-time measurement.
8. `13_final_results_and_figures.ipynb` - final tables and figures.

The ablation selected the simpler FPR-only objective because it matched the pairwise-plus-FPR variant on the development metrics without an additional measurable benefit from pairwise loss.

## Environment

The notebooks were run in Google Colab on a Tesla T4 GPU. Install the packages in `requirements.txt`, mount Google Drive, and set `PROJECT_DIR` in the setup cell to the local project directory. The notebooks retain the original Colab paths for reproducibility.

## Data notes

`data/train.csv` and `data/test.csv` are the small BIPIA-derived binary classification files used in the project. Large raw external corpora, Hugging Face cache files, and downloaded archives are intentionally excluded. The external sources are BIPIA, LLMail-Inject, and the Apache SpamAssassin public corpus.

## Reproducibility outputs

- `results/development/`: content-safe development metrics.
- `results/ablation/`: FPR-only ablation metrics.
- `results/external_evaluation/`: external FPR, cohort, and statistical-comparison tables.
- `results/training_time/`: FPR-only training-loop wall-clock time on Tesla T4.

## AI-use statement

AI assistants supported code drafting, debugging, experiment organization, figure preparation, and language editing. The author designed the protocol, executed experiments, audited overlap, interpreted outcomes, and verified reported values.
