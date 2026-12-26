# AI Use Log — DS-A4

## Purpose

This document records the use of AI assistance during the
development, analysis, and documentation of this project.

## Areas where AI assistance was used

AI assistance was used for:

1. Planning the machine-learning workflow.
2. Explaining dataset sampling and data leakage prevention.
3. Providing guidance on model implementation.
4. Explaining ROC-AUC, PR-AUC, Brier score, and calibration.
5. Assisting with bootstrap confidence interval implementation.
6. Guiding threshold and capacity-constrained analysis.
7. Supporting feature-slice and error analysis.
8. Drafting project documentation and README content.
9. Explaining Python and Google Colab errors when encountered.

## Human responsibilities

The project author was responsible for:

- Selecting and downloading the dataset.
- Running the code in Google Colab.
- Inspecting actual outputs.
- Reviewing model metrics and plots.
- Making decisions about the final experimental design.
- Recording deviations from the original protocol.
- Reviewing and adapting documentation before submission.

## Experimental transparency

The original experimental plan proposed five-fold
stratified cross-validation.

Due to computational time constraints, the final comparison
was revised to use a common stratified holdout split of
100,000 training events and 25,000 validation events.

This deviation is documented in PROTOCOL.md.

The reported numerical results are based on actual
computational outputs from the project, not invented values.

## AI limitations

AI-generated suggestions and explanations were treated
as assistance rather than scientific evidence.

All scientific conclusions remain subject to verification
against the dataset, implementation, and experimental results.

## Declaration

AI assistance was used as a support tool for programming,
methodological guidance, interpretation, and documentation.
The project author remains responsible for the submitted
code, analysis, conclusions, and compliance with course
academic-integrity requirements.
