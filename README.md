# Cervical Lesion Detection from Colposcopy Images

Binary classification of cervical lesions (*lesion* / *no lesion*) from colposcopic images, built as a full, leakage-aware pipeline: patient-level data cleaning, an explicit acquisition-only control model, eight model families benchmarked under a shared protocol, bootstrap confidence intervals, and a decision-threshold analysis — not just a single trained network.

> Originally built for a Knowledge Management course project at Universidad Católica de Santa María (UCSM), using the task as a vehicle to practice a rigorous, leakage-aware deep learning pipeline end to end.

## Why this project is structured the way it is

Most small medical-imaging datasets fail silently: a model can score well by learning the camera settings, the clinic's annotation habits, or a text overlay burned into the image — not the tissue. This project is built around ruling that out before trusting any AUC number:

- **An explicit acquisition-control baseline.** A logistic regression trained only on four non-diagnostic capture descriptors (ROI fraction, saturated-pixel fraction, pre-normalization brightness, magnification). If a deep model can't beat this by a statistically significant margin, it isn't "seeing" the lesion.
- **Patient-level, not image-level, splitting.** All images from one patient stay in the same split. A dataset with ~2.7 images/patient will silently leak between train and test if split by image instead.
- **Pixel-level artifact removal before modeling.** Burned-in text and specular highlights are detected and inpainted (LaMa) rather than cropped or ignored, since they correlate with acquisition settings, not pathology.
- **A held-out confidence interval on every comparison**, via patient-level bootstrap — not just a point-estimate AUC.

## Dataset

906 colposcopy images (332 patients), filtered from a larger public colposcopy dataset to pre-acetic-acid images at 5x/7x magnification, with Papanicolaou (Pap) cytology results used as an auxiliary label-consistency check. After outlier/duplicate removal, 826 images across 329 patients remain.

**Dataset source:** Adeleke, O. (2025). *Datasets for Artificial Intelligence (AI)-assisted Cervical Cancer Screening*. Mendeley Data, V1. https://doi.org/10.17632/j5mhfhxrwj.1 — [data.mendeley.com/datasets/j5mhfhxrwj/1](https://data.mendeley.com/datasets/j5mhfhxrwj/1)

The raw images are **not included in this repository** (clinical data distribution terms, and file size). The notebook expects the dataset to be downloaded separately and placed as described in `notebooks/colposcopy_lesion_classification.ipynb`, Section 0.

## Pipeline

| Stage | What happens |
|---|---|
| **EDA** | Inventory of 3,352 raw images across magnifications/timepoints; class balance; Pap-cytology cross-tabs |
| **Selection** | Filter to pre-acetic-acid, 5x/7x images; build the diagnostic label from colposcopy class + Pap concordance |
| **Cleaning** | Missing/illegible images, robust z-score outlier detection on brightness/sharpness/saturation, exact (MD5) + near-duplicate (perceptual hash) detection |
| **Pixel cleanup** | Static overlay-map detection of burned-in text/magnification labels, LaMa inpainting reconstruction |
| **Transform & normalize** | Vignette correction, ROI detection/crop, fixed-target brightness equalization (CIELAB L*), per-channel standardization fit on **training data only** |
| **Patient-level split** | Stratified by class, with a pre-reserved DEV subset excluded from the final test set to avoid filter-selection leakage |
| **Augmentation** | Training set balanced to 2,000 images/class via rotation, flips, and photometric jitter (train only, post-split) |
| **Modeling** | 8 architecture families, hyperparameter search, multi-seed training, test-time augmentation |
| **Evaluation** | Patient- and image-level AUC with bootstrap 95% CIs, ΔAUC vs. the acquisition-control baseline, accuracy/precision/recall/F1, decision-threshold analysis |

## Models benchmarked

- ResNet18, EfficientNet-B0, DenseNet121, a CNN trained from scratch (initial + hyperparameter-tuned versions)
- ViT-B/16 and Swin-T (vision transformers)
- DenseNet121 features + SVM
- A custom fusion model: EfficientNet-B3 + CBAM attention + explicit color/texture/vascularity features (GLCM, Frangi vesselness)
- A seed ensemble, a cross-architecture ensemble, and a stacked meta-learner over the strongest models
- Threshold-targeted variants of ResNet18/DenseNet121, tuned directly for balanced accuracy/precision/recall rather than AUC

## Results (test set: 70 patients, 191 images)

Model selection followed a pre-registered rule: pick the best architecture **by validation AUC**, then report its test performance — never pick the model that happens to score highest on the test set itself.

| Model | Test AUC (patient) | 95% CI | ΔAUC vs. control | 95% CI |
|---|---|---|---|---|
| Acquisition-control baseline | 0.642 | [0.517, 0.770] | — | — |
| **DenseNet121 (selected by validation AUC = 0.849)** | **0.831** | **[0.721, 0.932]** | **+0.189** | **[+0.032, +0.342]** |
| DenseNet121, tuned (best overall, test-selected) | 0.854 | [0.757, 0.935] | +0.213 | [+0.057, +0.351] |
| Stacking meta-learner (best overall, test-selected) | 0.858 | [0.760, 0.938] | +0.216 | [+0.064, +0.352] |

The improvement over the acquisition-control baseline is statistically significant (CI excludes zero) for every pretrained CNN/transformer family except the from-scratch CNN and the CBAM-fusion model. Full per-model results (AUC, accuracy, precision, recall, F1, specificity, at both image and patient level) are in [`results/results_table.md`](results/results_table.md).

**Limitations** (stated plainly, not glossed over): the effective sample size is small (~130 train / 70 test patients — augmentation inflates images, not patients); performance drops sharply on patients whose Pap cytology disagrees with the colposcopic label (AUC ≈ 0.40 on that subgroup), meaning the strong numbers above hold for the "clean-label" subset, not the full population; validation-set size makes hyperparameter/threshold selection noisy; and everything here is single-dataset, with no external validation yet.

## Repository structure

```
colposcopy-lesion-classification/
├── notebooks/
│   └── colposcopy_lesion_classification.ipynb   # full pipeline, as executed
├── results/
│   └── results_table.md                          # complete per-model metrics table
├── requirements.txt
└── README.md
```

## Requirements

See [`requirements.txt`](requirements.txt). The notebook was run on Google Colab with a T4 GPU; a GPU is required for the inpainting step and for training the CNN/transformer models in reasonable time.

## Notes on reproducibility

All random seeds are fixed (`SEED = 42`); the train/validation/test split and hyperparameter search are seeded and documented in-notebook. The notebook's prose and comments are in Spanish (the language of the original coursework); this README summarizes the methodology and results in English for portfolio purposes.
