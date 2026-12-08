# Neuronal Differentiation Analyzer

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://neuronal-differentiation-analyzer-nfe9izxqqhdmekgpf3lqxz.streamlit.app/)

An interpretable computer-vision pipeline and web app that measures how neuronal cells change shape between two microscopy images, predicts differentiation, and shows **which morphological changes the models rely on most**.

Research prototype · built on the public CoND dataset (SH-SY5Y cells, phase-contrast imaging) as a proxy for Ag–CS nanoparticle–treated cells · not for clinical use.

Developed as the **Software Engineering component** of a joint biomedical +
software engineering capstone project on green-synthesized silver–chitosan
nanoparticles for neural regeneration.

The system turns each microscopy image into five morphological measurements,
compares before vs. after treatment, and trains machine-learning models to
identify which changes are most associated with neuronal differentiation.

Because the target experimental dataset (Ag–CS nanoparticle-treated SH-SY5Y
cells) was not available during development, the pipeline was built and
validated on the public **funalab/CoND** dataset — the same cell line
(SH-SY5Y) and the same phase-contrast imaging — chosen as a close proxy so the
real data can be integrated later with minimal changes.

---

## Demo

**Live app:** https://neuronal-differentiation-analyzer-nfe9izxqqhdmekgpf3lqxz.streamlit.app/

![Image processing pipeline in the app: preprocessing, segmentation, detected regions and neurite skeleton](docs/app_pipeline.png)

---

## Feature importance (exploratory)

For day-number regression, all three models (SHAP for XGBoost and Random Forest, permutation importance for SVR) rank **branch count** first and **neurite density** second. For the differentiated-vs-undifferentiated classifier (SVC, permutation importance), **neurite density** and **neurite length** rank highest. **Circularity** ranks lowest for regression and among the lowest for classification.

These rankings come from models with limited predictive power (see Results) and should be read as hypothesis-generating.

![SHAP feature importance for XGBoost, regression target: day number](outputs/plots_CoND/shap_xgboost_CoND.png)

*SHAP feature importance — XGBoost, regression target: day number (days since treatment start), CoND. Source: `outputs/plots_CoND/shap_xgboost_CoND.png`.*

---

## Results (on the CoND proxy dataset)

| Task | Model | Metric | Value | Baseline |
| --- | --- | --- | --- | --- |
| Classification (differentiated vs. undifferentiated) | XGBoost | Accuracy / ROC-AUC (single 80/20 split) | 0.643 / 0.693 | majority class 60% |
| Classification (differentiated vs. undifferentiated) | Random Forest | Accuracy / ROC-AUC (single 80/20 split) | 0.643 / 0.669 | majority class 60% |
| Classification (differentiated vs. undifferentiated) | SVC | Accuracy / ROC-AUC (single 80/20 split) | 0.643 / 0.673 | majority class 60% |
| Regression (day number) | SVR (best) | R² (leave-one-dish-out CV) | 0.135 ± 0.075 | — |
| Regression (day number) | Random Forest | R² (leave-one-dish-out CV) | 0.018 ± 0.058 | — |
| Regression (day number) | XGBoost | R² (leave-one-dish-out CV) | −0.090 ± 0.052 | — |

Regression is evaluated with leave-one-dish-out cross-validation (4 folds, one per CoND dish; mean ± SD across folds). Classification is evaluated on a single 80/20 split (70 test pairs: 42 differentiated, 28 undifferentiated), because the classification set has no dish structure; the 60% baseline is the majority class of that test split. Classification pairs are synthetic (undifferentiated → differentiated vs. undifferentiated → undifferentiated). Values are rounded to three decimals from `outputs/results_CoND/`.

The live app uses the **Random Forest regressor** (`outputs/models_CoND/rf_model.pkl`; leave-one-dish-out R² = 0.018 ± 0.058).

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
| 8 | Model training | XGBoost, Random Forest, SVM — regression + classification, with leave-one-dish-out CV (regression) |
| 9 | Interpretability | SHAP (tree models) + permutation importance (SVM) |

**Five features:** soma area, neurite length, branch count, neurite density, circularity.

### Tech stack

- **Image processing:** scikit-image, Pillow, SciPy (deployed app & `pipeline_utils.py`); OpenCV is used in the notebook and unit tests.
- **Machine learning:** scikit-learn (Random Forest, SVM, scaling, metrics), XGBoost, SHAP.
- **App & config:** Streamlit, PyYAML, joblib.

---

## Setup & usage

### Setup

**Local (conda):**
```bash
conda env create -f environment_local.yml
conda activate Capstone
```

**Or with pip:**
```bash
pip install -r requirements.txt
```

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

## Repository structure

Files marked **primary** belong to the CoND pipeline reported above; files marked **prototype** come from an earlier development stage on sample images and are kept for reference.

```
neuronal-differentiation-analyzer/
├── app.py                    # Streamlit web application (primary)
├── requirements.txt          # pip dependencies (Streamlit Cloud)
├── environment_local.yml     # conda environment (local development)
├── packages.txt              # system packages for Streamlit Cloud
├── LICENSE                   # MIT licence
├── config/
│   ├── config.yaml           # prototype pipeline config
│   └── config_CoND.yaml      # CoND dataset config (primary)
├── docs/                     # README images
├── notebooks/
│   ├── pipeline.ipynb        # prototype pipeline
│   ├── patch_manifest.csv    # prototype patch list
│   └── pipeline_CoND.ipynb   # CoND pipeline (primary)
├── src/
│   ├── __init__.py
│   └── pipeline_utils.py     # shared preprocessing + feature functions
├── tests/
│   └── test_pipeline.py      # unit tests for the core utilities
└── outputs/
    ├── features/             # prototype feature CSVs
    ├── plots/                # prototype figures
    ├── features_CoND/        # extracted feature CSVs (primary)
    ├── models_CoND/          # trained models (.pkl) used by the app (primary)
    ├── plots_CoND/           # generated figures (primary)
    └── results_CoND/         # metrics CSVs (primary)
```

---

## Limitations & next steps

### What this prototype can and cannot claim

- **Unpaired before/after images.** CoND does not track individual cells over time, so each "before/after" pair compares different cells. This caps predictive performance by design of the data, not only of the models.
- **Modest predictive performance.** Classification is a few points above the majority-class baseline, and regression explains a small share of the variance. We report these results as they are.
- **Small dataset.**
- **Live demo is illustrative.** The app shows a single model's prediction and a stage description for each upload. Given the limited predictive power reported above, these stage labels should not be read as reliable; the numbers in the Results table are the reference.
- **Proxy data.** The target Ag–CS nanoparticle dataset was not available during development, and nanoparticle concentration metadata is not yet integrated.

### Next steps

1. Replace pseudo-pairs with a condition-level design: compare morphology *distributions* across treatment, dose and time instead of pairing different cells.
2. Integrate the real Ag–CS dataset and concentration metadata. The pipeline is config-driven, so only the data-loading step should change.
3. Validate segmentation against an independent reference segmentation.
4. Test generalisation on a second public SH-SY5Y dataset.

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

---

## Data source & licence

Dataset: [funalab/CoND](https://github.com/funalab/CoND) (SH-SY5Y phase-contrast
microscopy, Keio University). The funalab/CoND code repository is MIT-licensed;
the image dataset is distributed separately by its authors.

The code and documentation in this repository are released under the
[MIT License](LICENSE). The CoND images and derived images under `data/` are
third-party data and are not covered by this licence.
