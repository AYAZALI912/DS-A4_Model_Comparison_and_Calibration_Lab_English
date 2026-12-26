# Experimental Protocol — DS-A4

## Project
Model Comparison and Probability Calibration for Higgs Boson
Signal Detection Using Machine Learning

## 1. Dataset
- Dataset: UCI HIGGS simulated Monte Carlo dataset.
- Development population: first 10,500,000 events.
- Sampling: 500,000 events selected uniformly without replacement.
- Sampling seed: 42.
- Sample file: HIGGS_development_sample_500k.csv.gz.
- Target: 0 = background, 1 = signal.
- Features: 28 numerical input features.
- source_row_index is an identifier and is excluded from model inputs.
- The final official 500,000 events were reserved and not used.

## 2. Experimental revision
The initial plan proposed five-fold stratified cross-validation.
Due to computational time constraints, the final comparative
experiment used one common stratified holdout split:

- Training events: 100,000.
- Validation events: 25,000.
- Split random seed: 42.
- Stratification: target class.
- All three final comparison models used the same validation events.

The earlier Logistic Regression five-fold OOF experiment was
retained as a preliminary baseline, not as the basis of the
final three-model comparison.

## 3. Models

### Logistic Regression
- StandardScaler in a pipeline.
- C = 1.0.
- max_iter = 1000.
- random_state = 42.

### Random Forest
- n_estimators = 50.
- max_depth = 15.
- min_samples_leaf = 5.
- max_features = sqrt.
- n_jobs = 2.
- random_state = 42.

### HistGradientBoosting
- max_iter = 150.
- learning_rate = 0.1.
- max_leaf_nodes = 31.
- l2_regularization = 1.0.
- random_state = 42.

## 4. Evaluation
- ROC-AUC.
- PR-AUC.
- Brier score.
- Expected Calibration Error.
- Reliability diagram.
- Threshold analysis.
- Capacity-constrained review analysis.
- Cost-sensitivity analysis.
- Paired bootstrap confidence intervals:
  300 stratified resamples of the common validation set.
- Feature-slice analysis:
  quartiles of features 22–28.
- Counterexample analysis:
  false positives and false negatives at threshold 0.5.

## 5. Final comparative results

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.67874 | 0.68175 |
| Random Forest | 0.79343 | 0.81223 |
| HistGradientBoosting | 0.80419 | 0.82304 |

HistGradientBoosting achieved the strongest validation performance.

## 6. Limitations
- The dataset consists of simulated Monte Carlo events,
  not real detector observations.
- Final model comparison used one holdout split rather than
  completed five-fold cross-validation for all models.
- Bootstrap intervals quantify uncertainty conditional on
  the selected validation sample.
- Generic feature names prevent direct physical interpretation
  of individual feature-slice and counterexample patterns.
- The capacity and cost scenarios are illustrative assumptions,
  not actual experimental operating requirements.
- No claims about LHAASO detector performance are made.

## 7. Reproducibility
- Sampling seed: 42.
- Split seed: 42.
- Model random states: 42.
- Validation predictions and analysis tables are saved
  under the results/ directory.
- Figures are saved as PNG files.
