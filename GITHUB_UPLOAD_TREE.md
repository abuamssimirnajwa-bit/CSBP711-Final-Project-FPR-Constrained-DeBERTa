# Files prepared for GitHub

Upload the entire contents of this folder to one new GitHub repository named:

`CSBP711-Final-Project-FPR-Constrained-DeBERTa`

```text
CSBP711-Final-Project-FPR-Constrained-DeBERTa/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   ├── train.csv
│   └── test.csv
├── figures/
│   ├── clean_development_recall_fpr.png
│   └── final_external_fpr_comparison.png
├── notebooks/
│   ├── 01_project_setup_and_protocol.ipynb
│   ├── 06_llmail_external_data_audit.ipynb
│   ├── 09_pairwise_fpr_constrained_deberta.ipynb
│   ├── 10_spamassassin_final_clean_audit.ipynb
│   ├── 11_final_spamassassin_evaluation.ipynb
│   ├── 12_pairwise_ablation_development.ipynb
│   ├── 12_fpr_only_training_time_benchmark.ipynb
│   └── 13_final_results_and_figures.ipynb
└── results/
    ├── protocol/
    ├── development/
    ├── ablation/
    ├── external_evaluation/
    └── training_time/
```

Included:

- Eight final/relevant Colab notebooks.
- Small BIPIA-derived train/test data.
- Two final figures.
- Selected protocol, development, ablation, external-evaluation, and training-time outputs.
- `README.md`, `requirements.txt`, and `.gitignore`.

Intentionally excluded from the original Drive export:

- Hugging Face cache and lock files.
- Raw extracted SpamAssassin email files and downloaded archives.
- Large prediction files, duplicate progress files, and abandoned intermediate experiments.
- Model weights and Colab runtime artifacts.

This keeps the repository compact, readable, and focused on the final research story while retaining the final notebooks and reported outputs.
