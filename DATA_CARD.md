# Data Card — UCI HIGGS Dataset

## 1. Dataset identity

- Name: HIGGS
- Source: UCI Machine Learning Repository
- URL: https://archive.ics.uci.edu/dataset/280/higgs
- Data type: Simulated Monte Carlo particle-collision events
- Task: Binary classification

## 2. Dataset composition

The original dataset contains 11 million simulated events.

For this project, a development population consisting of the
first 10.5 million events was used to obtain a random sample
of 500,000 events without replacement.

Sampling random seed: 42.

The sampled dataset contains:
- 500,000 events
- 28 numerical input features
- 1 binary target column
- 1 source-row identifier retained for traceability

## 3. Target variable

| Label | Meaning | Sample count |
|---|---|---:|
| 0 | Background | 234,522 |
| 1 | Signal | 265,478 |

The target represents the simulated event class.

## 4. Features

The dataset contains 28 numerical features.

The first 21 features are low-level kinematic variables,
while the remaining seven are high-level derived variables.

The source feature names are represented in this project
as feature_01 through feature_28.

The source_row_index field is an identifier and must not
be used as a predictive feature.

## 5. Intended use

This dataset is used for:
- Educational machine-learning experiments.
- Comparing classification algorithms.
- Studying probability calibration.
- Exploring classification thresholds and error trade-offs.
- Learning statistical evaluation methods in particle physics.

## 6. Limitations and risks

- Events are simulated, not direct detector measurements.
- Results depend on the simulation and dataset construction.
- Model performance may not transfer to real experimental data.
- Generic feature labels limit physical interpretation.
- The validation sample does not establish generalization
  to independent experimental datasets.
- This project does not claim operational performance
  for LHAASO or any other detector.

## 7. Data handling

- Sampling was performed without replacement.
- The sampling seed was fixed at 42.
- A common stratified training-validation split was used
  for the final three-model comparison.
- The final official 500,000 events were reserved and unused.
- The source-row identifier was excluded from model training.

## 8. Ethical and scientific considerations

This is a scientific educational dataset. The main risks
are overinterpreting simulated results, confusing simulation
with experimental evidence, and reporting performance without
documenting the evaluation procedure.

All conclusions should remain within the scope of the
simulated dataset and the validation design described
in PROTOCOL.md.
