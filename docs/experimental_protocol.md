# Experimental Protocol

## Purpose

This document describes the principal cross-tool experiment reported in the thesis. Use the final executed notebook as the authoritative source for implementation details and numerical outputs.

## M1: source tools to unseen target tool

### Data allocation

| Role | Tool(s) | Data |
|---|---|---|
| Source/training | T1 and T2 | 44 healthy passes, VB < 30 µm |
| Target/test | T3 | 145 passes |
| T3 normal group | T3 | 85 passes, VB < 80 µm |
| T3 heavy-wear group | T3 | 60 passes, VB ≥ 80 µm |

The target tool is held out from detector training. Preserve this separation when rerunning or extending the experiment.

## Procedure

1. **Load the dataset.** Obtain the dataset from its original provider and follow its access and licence conditions. The raw dataset is not distributed in this repository by default.
2. **Prepare the source and target data.** Reproduce the T1/T2 healthy training selection and the T3 held-out evaluation selection used by the thesis.
3. **Preprocess the signals.** Apply the preprocessing implemented in the thesis notebook.
4. **Extract features.** Reproduce the notebook's 30 candidate features.
5. **Select features.** Reproduce the selection procedure that retains 14 features. Do not use T3 test labels to select features.
6. **Fit anomaly detectors.** Train the evaluated unsupervised models using the source healthy training data and the parameters recorded in the notebook.
7. **Generate anomaly scores.** Score the held-out T3 observations using the fitted models.
8. **Evaluate threshold transfer.** Calculate the reported oracle and deployable metrics according to the notebook. Keep oracle results clearly labelled as non-deployable diagnostics.
9. **Evaluate feature shift and correction.** Reproduce the KS-based distribution analysis and the feature normalisation/correction experiments.
10. **Evaluate warm-up calibration.** Reproduce the 5-pass and 10-pass unlabelled warm-up settings and the threshold-calibration procedures documented in the notebook.
11. **Export results.** Compare regenerated tables and figures with the thesis report. Record any differences rather than manually editing outputs to force agreement.

## Reporting rules

- Report the exact data split and wear criteria alongside each metric.
- Do not describe oracle metrics as expected deployment performance.
- Clearly state when a method uses target-tool warm-up observations.
- Do not use target-test labels for model fitting, feature selection, or threshold selection in a deployable evaluation.
- Record software versions, random seeds, and any deviations from the thesis notebook when reproducing the experiment.

## Reproducibility note

The repository's `requirements.txt` provides a starting dependency list, not a guarantee of bit-for-bit reproduction. Exact reproduction may depend on the original dataset version, preprocessing, library versions, random seeds, notebook execution order, and the environment in which the thesis results were generated.
