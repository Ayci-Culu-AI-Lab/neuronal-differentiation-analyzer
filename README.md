# 🧬 Neuronal Differentiation Analyzer

A computational pipeline and web app that measure how neuronal cells change
shape between a *before* and an *after* microscopy image, and predict whether
they are differentiating — along with which morphological changes drive the
prediction.

Developed as the **Software Engineering component** of a joint biomedical +
software engineering capstone project on green-synthesized silver–chitosan
nanoparticles for neural regeneration.

> **Research prototype — not for clinical or production use.**

---

## Overview

The system turns each microscopy image into five morphological measurements,
compares before vs. after treatment, and trains machine-learning models to
identify which changes are most associated with neuronal differentiation.

Because the target experimental dataset (Ag–CS nanoparticle-treated SH-SY5Y
cells) was not available during development, the pipeline was built and
validated on the public **funalab/CoND** dataset — the same cell line
(SH-SY5Y) and the same phase-contrast imaging — chosen as a close proxy so the
real data can be integrated later with minimal changes.

**Primary finding:** across all three models and both interpretability methods,
changes in **neurite density** and **neurite length** were the most informative
signals of differentiation; **circularity** the least.

---

## Pipeline (9 modules)

| # | Module | What it does |
|---|--------|--------------|
| 1 | Preprocessing | Load, resize, CLAHE contrast, Gaussian blur |
| 2 | Patch generation | *(Not applied to CoND — images are already single-cell crops)* |
| 3 | Feature extraction | Watershed segmentation + 5 shape features per image |
| 4 | Before/After tables | Split features into pre- and post-treatment sets |
| 5 | Delta computation | Compute change (after − before) per feature pair |
| 6 | Dataset construction | Assemble tabular dataset; split train/test |
| 7 | Jitter augmentation | Gaussian noise on the **training split only** |
| 8 | Model training | XGBoost, Random Forest, SVM — regression + classification, with leave-one-dish-out CV |
| 9 | Interpretability | SHAP (tree models) + permutation importance (SVM) |

**Five features:** soma area, neurite length, branch count, neurite density, circularity.

---

## Repository structure

```
neuronal-differentiation-analyzer/
├── app.py                    # Streamlit web application
├── requirements.txt          # pip dependencies (Streamlit Cloud)
├── environment_local.yml     # conda environment (local development)
├── packages.txt              # system packages for Streamlit Cloud
├── config/
│   ├── config.yaml           # prototype pipeline config
│   └── config_CoND.yaml      # CoND dataset config (primary)
├── notebooks/
│   ├── pipeline.ipynb        # prototype pipeline
│   └── pipeline_CoND.ipynb   # CoND pipeline (primary)
├── src/
│   ├── __init__.py
│   └── pipeline_utils.py     # shared preprocessing + feature functions
├── tests/
│   └── test_pipeline.py      # unit tests for the core utilities
└── outputs/
    ├── features_CoND/        # extracted feature CSVs
    ├── models_CoND/          # trained models (.pkl)
    ├── plots_CoND/           # generated figures
    └── results_CoND/         # metrics CSVs
```

---

## Tech stack

- **Image processing:** scikit-image, Pillow, SciPy (deployed app & `pipeline_utils.py`); OpenCV is used in the notebook and unit tests.
- **Machine learning:** scikit-learn (Random Forest, SVM, scaling, metrics), XGBoost, SHAP.
- **App & config:** Streamlit, PyYAML, joblib.

---

## Setup

**Local (conda):**
```bash
conda env create -f environment_local.yml
conda activate Capstone
```

**Or with pip:**
```bash
pip install -r requirements.txt
```

---

## Usage

### Run the pipeline notebook
Place the CoND dataset under `data/CoND/`, then open
`notebooks/pipeline_CoND.ipynb`. Set the mode in `config/config_CoND.yaml`
(`ml.task: "classification"` or `"regression"`) and run all cells. This
produces the feature CSVs, trained models, and plots in `outputs/`.

### Run the web app
```bash
streamlit run app.py
```
Requires `outputs/models_CoND/rf_model.pkl` and `scaler.pkl` (produced by
Module 8 in the notebook). Upload a *before* and an *after* image to get the
segmentation, the five measurements, the change between them, and a predicted
differentiation stage.

**Deployment:** Deployed on Streamlit Community Cloud.

### Run the tests
```bash
pytest tests/test_pipeline.py -v
```
*(The test suite uses OpenCV to generate synthetic fixtures, so install
`opencv-python` locally if it isn't already in your environment.)*

---

## Results (on the CoND proxy dataset)

- **Classification** (differentiated vs. undifferentiated): ~64.3% accuracy,
  ROC-AUC ≈ 0.69, above the 60% majority-class baseline.
- **Regression** (day-number prediction): best model SVR, R² = 0.135 ± 0.075
  (leave-one-dish-out cross-validation).
- **Feature importance:** neurite density and neurite length rank highest
  across models; circularity lowest.

---

## Limitations

The CoND proxy dataset does not track individual cells over time, so before/after
pairs compare *different* cells — which caps predictive accuracy (a property of
the data, not the pipeline). The dataset is also small, and nanoparticle
concentration metadata is not yet integrated. The core deliverable is the
reproducible, modular pipeline and the direction of the finding; because the
design is modular and config-driven, integrating the real Ag–CS dataset later
requires changing only the data-loading step.

---

## Authors & contributions

Software Engineering team (equal 50/50 effort):

- **Cansu Culu** — Software architecture and pipeline design: the modular
  9-module pipeline, YAML-based configuration, shared utility module
  (`pipeline_utils.py`), and CoND dataset integration. Model evaluation and
  interpretability: leave-one-dish-out cross-validation, SHAP and permutation
  importance, cross-model feature ranking. Streamlit web app development and
  deployment.
- **Mina Ezo Aycı** — Data processing and feature engineering: image
  preprocessing (CLAHE + Gaussian blur), the five morphological features,
  delta computation, and jitter augmentation (including identifying and fixing
  a data-leakage issue). Machine-learning model development: XGBoost, Random
  Forest, and SVM across regression and classification modes. Unit-test suite.
- Advisor: **Prof. Derya Bodur**

Part of the Bahçeşehir University capstone project (2026), with the biomedical
engineering team responsible for nanoparticle synthesis and characterization.

## Acknowledgements

Dataset: [funalab/CoND](https://github.com/funalab/CoND) (SH-SY5Y phase-contrast
microscopy, Keio University, MIT License).
