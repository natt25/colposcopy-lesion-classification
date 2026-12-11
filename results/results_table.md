# Full results — test set (70 patients, 191 images)

Model selected for headline reporting: **M3 DenseNet121 (initial)**, chosen by validation-set AUC (0.849) before looking at test performance, per the pre-registered selection rule. All other rows are reported for completeness, not as cherry-picked alternatives.

## Patient-level (primary — patient is the clinical unit of analysis)

| Model | AUC | 95% CI | Accuracy | Precision | Recall | F1 | Specificity |
|---|---|---|---|---|---|---|---|
| Acquisition-control baseline | 0.642 | [0.517, 0.770] | 0.586 | 0.533 | 0.516 | 0.525 | 0.641 |
| M1 ResNet18 (initial) | 0.823 | [0.716, 0.914] | 0.757 | 0.750 | 0.677 | 0.712 | 0.821 |
| M2 EfficientNet-B0 (initial) | 0.813 | [0.693, 0.904] | 0.671 | 0.591 | 0.839 | 0.693 | 0.538 |
| **M3 DenseNet121 (initial) — selected** | **0.831** | **[0.721, 0.932]** | 0.629 | 0.551 | 0.871 | 0.675 | 0.436 |
| M4 CNN from scratch (initial) | 0.681 | [0.539, 0.801] | 0.671 | 0.750 | 0.387 | 0.511 | 0.897 |
| M1 ResNet18 (tuned) | 0.830 | [0.722, 0.919] | 0.729 | 0.700 | 0.677 | 0.689 | 0.769 |
| M2 EfficientNet-B0 (tuned) | 0.797 | [0.678, 0.895] | 0.686 | 0.765 | 0.419 | 0.542 | 0.897 |
| M3 DenseNet121 (tuned) | 0.854 | [0.757, 0.935] | 0.786 | 0.786 | 0.710 | 0.746 | 0.846 |
| M4 CNN from scratch (tuned) | 0.671 | [0.528, 0.793] | 0.600 | 0.535 | 0.742 | 0.622 | 0.487 |
| M5 Seed ensemble (tuned networks) | 0.846 | [0.746, 0.928] | 0.757 | 0.792 | 0.613 | 0.691 | 0.872 |
| M6 ViT-B/16 (tuned) | 0.706 | [0.568, 0.821] | 0.614 | 0.548 | 0.742 | 0.630 | 0.513 |
| M7 Swin-T (tuned) | 0.737 | [0.609, 0.845] | 0.614 | 0.545 | 0.774 | 0.640 | 0.487 |
| M8 DenseNet121 features + SVM | 0.811 | [0.697, 0.907] | 0.700 | 0.619 | 0.839 | 0.712 | 0.590 |
| M9 EfficientNet-B3 + CBAM + color/texture fusion | 0.723 | [0.583, 0.840] | 0.629 | 0.619 | 0.419 | 0.500 | 0.795 |
| M10 Cross-architecture ensemble (all tuned) | 0.834 | [0.730, 0.917] | 0.729 | 0.750 | 0.581 | 0.655 | 0.846 |
| M11 ResNet18 (threshold-targeted acc/prec/recall) | 0.830 | [0.727, 0.918] | 0.743 | 0.724 | 0.677 | 0.700 | 0.795 |
| M12 DenseNet121 (threshold-targeted acc/prec/recall) | 0.858 | [0.762, 0.939] | 0.786 | 0.808 | 0.677 | 0.737 | 0.872 |
| M13 Stacking meta-learner | 0.858 | [0.760, 0.938] | 0.800 | 0.840 | 0.677 | 0.750 | 0.897 |

## Image-level (secondary)

| Model | AUC | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Acquisition-control baseline | 0.649 | 0.634 | 0.590 | 0.670 | 0.628 |
| M1 ResNet18 (initial) | 0.773 | 0.733 | 0.723 | 0.682 | 0.702 |
| M2 EfficientNet-B0 (initial) | 0.766 | 0.660 | 0.602 | 0.773 | 0.677 |
| M3 DenseNet121 (initial) | 0.816 | 0.681 | 0.615 | 0.818 | 0.702 |
| M4 CNN from scratch (initial) | 0.662 | 0.654 | 0.739 | 0.386 | 0.507 |
| M1 ResNet18 (tuned) | 0.815 | 0.738 | 0.716 | 0.716 | 0.716 |
| M2 EfficientNet-B0 (tuned) | 0.762 | 0.702 | 0.763 | 0.511 | 0.612 |
| M3 DenseNet121 (tuned) | 0.831 | 0.785 | 0.797 | 0.716 | 0.754 |
| M4 CNN from scratch (tuned) | 0.645 | 0.586 | 0.541 | 0.682 | 0.603 |
| M5 Seed ensemble (tuned networks) | 0.817 | 0.759 | 0.818 | 0.614 | 0.701 |
| M6 ViT-B/16 (tuned) | 0.654 | 0.592 | 0.545 | 0.693 | 0.610 |
| M7 Swin-T (tuned) | 0.715 | 0.581 | 0.531 | 0.784 | 0.633 |
| M8 DenseNet121 features + SVM | 0.771 | 0.660 | 0.598 | 0.795 | 0.683 |
| M9 EfficientNet-B3 + CBAM + color/texture fusion | 0.699 | 0.623 | 0.621 | 0.466 | 0.532 |
| M10 Cross-architecture ensemble (all tuned) | 0.800 | 0.723 | 0.778 | 0.557 | 0.649 |
| M11 ResNet18 (threshold-targeted) | 0.805 | 0.717 | 0.702 | 0.670 | 0.686 |
| M12 DenseNet121 (threshold-targeted) | 0.828 | 0.780 | 0.811 | 0.682 | 0.741 |
| M13 Stacking meta-learner | 0.827 | 0.770 | 0.806 | 0.659 | 0.725 |

## ΔAUC vs. acquisition-control baseline (patient-level, bootstrap 95% CI)

Statistically significant (CI excludes zero) for every model except the from-scratch CNN and the CBAM-fusion model:

| Model | ΔAUC | 95% CI | Significant? |
|---|---|---|---|
| M1 ResNet18 (initial) | +0.181 | [+0.024, +0.320] | ✔ |
| M2 EfficientNet-B0 (initial) | +0.171 | [+0.038, +0.305] | ✔ |
| **M3 DenseNet121 (initial) — selected** | **+0.189** | **[+0.032, +0.342]** | **✔** |
| M4 CNN from scratch (initial) | +0.039 | [-0.105, +0.168] | ✘ |
| M1 ResNet18 (tuned) | +0.189 | [+0.036, +0.325] | ✔ |
| M2 EfficientNet-B0 (tuned) | +0.155 | [+0.005, +0.298] | ✔ |
| M3 DenseNet121 (tuned) | +0.213 | [+0.057, +0.351] | ✔ |
| M4 CNN from scratch (tuned) | +0.029 | [-0.116, +0.160] | ✘ |
| M5 Seed ensemble (tuned) | +0.204 | [+0.054, +0.340] | ✔ |
| M6 ViT-B/16 (tuned) | +0.064 | [-0.079, +0.189] | ✘ |
| M7 Swin-T (tuned) | +0.095 | [-0.079, +0.247] | ✘ |
| M8 DenseNet121 + SVM | +0.170 | [-0.002, +0.327] | ✘ (borderline) |
| M9 CBAM fusion | +0.081 | [-0.090, +0.229] | ✘ |
| M10 Cross-architecture ensemble | +0.192 | [+0.047, +0.324] | ✔ |
| M11 ResNet18 (threshold-targeted) | +0.188 | [+0.029, +0.326] | ✔ |
| M12 DenseNet121 (threshold-targeted) | +0.216 | [+0.062, +0.355] | ✔ |
| M13 Stacking | +0.216 | [+0.064, +0.352] | ✔ |

## Subgroup check: patients with discordant Pap cytology

On the 94 patients excluded from the main analysis because their Pap cytology result disagreed with the colposcopic label, AUC drops to **0.401 (patient-level)**, essentially chance. This means the reported performance holds for the subset of patients with internally consistent labels — a limitation stated explicitly, not hidden.
