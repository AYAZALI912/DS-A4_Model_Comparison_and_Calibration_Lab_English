# Model Comparison and Probability Calibration for Higgs Boson Signal Detection Using Machine Learning

## Project Overview

This project investigates machine-learning classification of simulated
Higgs boson signal and background events using the UCI HIGGS dataset.

Three classification algorithms are compared:

1. Logistic Regression
2. Random Forest
3. HistGradientBoosting

The study evaluates classification performance, probability calibration,
threshold selection, uncertainty, and model failure cases.

**Important:** This is an educational analysis of simulated Monte Carlo
data. It is not an analysis of real LHAASO detector observations.

## Research Objectives

- Compare linear and tree-based classification models.
- Evaluate discrimination using ROC-AUC and PR-AUC.
- Assess probability calibration using Brier score and ECE.
- Investigate threshold and review-capacity trade-offs.
- Quantify validation uncertainty using paired bootstrap resampling.
- Examine model performance across feature slices.
- Identify confidently misclassified signal and background events.

## Dataset

Source: [UCI HIGGS Dataset](https://archive.ics.uci.edu/dataset/280/higgs)

- Development population: first 10.5 million events.
- Sample size: 500,000 events.
- Sampling: uniform random sampling without replacement.
- Sampling seed: 42.
- Input features: 28 numerical variables.
- Target: 0 = background, 1 = signal.

The final official 500,000 events were reserved and not used.

The source row identifier was retained for traceability but excluded
from model training.

## Methodology

### Experimental design

The initial plan proposed five-fold stratified cross-validation.
Due to computational constraints, the final three-model comparison
used a common stratified holdout split:

| Partition | Events |
|---|---:|
| Training | 100,000 |
| Validation | 25,000 |

All three models were evaluated on identical validation events.

A preliminary five-fold Logistic Regression experiment was also
conducted, but it is not used as the basis of the final comparison.

### Models

**Logistic Regression**
- StandardScaler
- C = 1.0
- max_iter = 1000

**Random Forest**
- 50 trees
- max_depth = 15
- min_samples_leaf = 5
- max_features = sqrt

**HistGradientBoosting**
- max_iter = 150
- learning_rate = 0.1
- max_leaf_nodes = 31
- l2_regularization = 1.0

Random state: 42.

## Results

### Model comparison

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.67874 | 0.68175 |
| Random Forest | 0.79343 | 0.81223 |
| HistGradientBoosting | **0.80419** | **0.82304** |

HistGradientBoosting achieved the highest ROC-AUC and PR-AUC
on the common validation set.

### Probability calibration

| Model | Brier Score | ECE |
|---|---:|---:|
| Logistic Regression | 0.22408 | 0.02106 |
| Random Forest | 0.18742 | 0.04709 |
| HistGradientBoosting | **0.17987** | **0.01015** |

Lower values indicate better calibration.

HistGradientBoosting achieved the lowest Brier score and ECE
among the three evaluated models.

### Bootstrap uncertainty

Three hundred paired stratified bootstrap resamples were used.

| Comparison | Metric | Mean Difference | 95% CI |
|---|---|---:|---:|
| HGB - RF | ROC-AUC | 0.01072 | [0.00857, 0.01299] |
| HGB - RF | PR-AUC | 0.01076 | [0.00842, 0.01347] |
| HGB - LR | ROC-AUC | 0.12529 | [0.11892, 0.13112] |
| HGB - LR | PR-AUC | 0.14088 | [0.13385, 0.14780] |

All paired intervals are above zero, indicating an advantage
for HistGradientBoosting on this validation sample.

These intervals are conditional on the selected validation set.

### Threshold and capacity analysis

A hypothetical review capacity of 5,000 events (20% of the
25,000-event validation set) was investigated.

| Model | Precision | Recall |
|---|---:|---:|
| Logistic Regression | 0.7150 | 0.2676 |
| Random Forest | 0.8794 | 0.3292 |
| HistGradientBoosting | **0.8928** | **0.3342** |

HistGradientBoosting achieved the highest precision and recall
under this illustrative capacity constraint.

The scenario is not based on actual experimental operating costs
or LHAASO review requirements.

## Error Analysis

At a probability threshold of 0.5, HistGradientBoosting produced:

- False positives: 3,526
- False negatives: 3,382

Some misclassified events received highly confident incorrect
probabilities. This demonstrates that strong aggregate performance
does not eliminate individual classification errors.

Feature-slice analysis across quartiles of features 22–28 found
that HistGradientBoosting achieved the highest ROC-AUC and PR-AUC
in all 28 feature-quartile comparisons.

Feature names are generic, so no unsupported physical
interpretation is assigned to individual variables.

## Figures

### ROC Curve Comparison

![ROC comparison](figures_roc_comparison.png)

### Precision-Recall Curve Comparison

![Precision-Recall comparison](figures_pr_comparison.png)

### HistGradientBoosting Confusion Matrix

![Confusion matrix](figures_hgb_confusion_matrix.png)

### Reliability Diagram

![Reliability diagram](figures_reliability_diagram.png)

## Repository Structure

```text
DS-A4-Model-Comparison-and-Calibration/
│
├── README.md
├── PROTOCOL.md
├── DATA_CARD.md
├── AI_USE_LOG.md
│
├── results/
│   ├── model_metrics.csv
│   ├── random_forest_validation_predictions.csv
│   ├── calibration_metrics.csv
│   ├── reliability_bins.csv
│   ├── paired_predictions.csv
│   ├── bootstrap_confidence_intervals.csv
│   ├── paired_bootstrap_differences.csv
│   ├── threshold_analysis.csv
│   ├── cost_sensitivity_analysis.csv
│   ├── feature_slice_analysis.csv
│   ├── hgb_misclassified_events.csv
│   └── hgb_top_counterexamples.csv
│
└── figures/
    ├── figures_roc_comparison.png
    ├── figures_pr_comparison.png
    ├── figures_hgb_confusion_matrix.png
    └── figures_reliability_diagram.png
```

The figures and results are saved in the Colab working directory;
organize them into the displayed repository structure when uploading.

## Limitations

1. The dataset contains simulated Monte Carlo events rather than
   real detector observations.
2. The final comparison uses one holdout split, not completed
   five-fold cross-validation for every model.
3. Bootstrap intervals describe uncertainty conditional on
   the selected validation sample.
4. Generic feature names limit physical interpretation.
5. Capacity and cost assumptions are illustrative.
6. Results should not be interpreted as measured LHAASO performance.

## Reproducibility

- Sampling seed: 42
- Train-validation split seed: 42
- Model random states: 42
- Detailed experimental settings: `PROTOCOL.md`

## Conclusion

Among the three evaluated algorithms, HistGradientBoosting
achieved the strongest discrimination and probability calibration
on the selected validation sample. It also maintained its
advantage across the investigated feature slices.

The analysis highlights the importance of evaluating not only
classification scores but also calibration, threshold trade-offs,
statistical uncertainty, and individual failure cases.

## Acknowledgement

Dataset: UCI Machine Learning Repository — HIGGS.

This project was conducted as part of Data Science coursework.
