# Research & Evaluation Plan

## Recommended research objectives

1. Design a unified dashboard for selected banking operations and risk indicators.
2. Develop a data preparation and profiling pipeline for the approved banking dataset.
3. Evaluate a selected predictive task using an appropriate baseline and validation strategy.
4. Design a multi-agent workflow for task routing, summarisation and audit logging.
5. Assess usability, correctness, explainability and limitations of the academic prototype.

## Do not assume a target label

Before training, inspect the actual workbook, data dictionary and provenance. Confirm that the target exists, is meaningful, is observed after the prediction time, and is not derived from information unavailable at prediction time. If the workbook has no valid target, use an explicitly unsupervised exploratory task or collect a properly labelled dataset with permission.

## Evaluation metrics

| Task | Suggested metrics |
|---|---|
| Fraud / rare-event classification | PR-AUC, recall, precision, F1, confusion matrix, false-positive rate, calibration |
| Loan default classification | ROC-AUC, PR-AUC, recall, precision, calibration, subgroup performance |
| Customer churn | PR-AUC, recall at operational capacity, calibration, lift |
| Forecasting | MAE, RMSE, MAPE where valid, residual diagnostics |
| Clustering | Silhouette plus domain interpretation and stability |
| Workflow usability | Task completion, time, error rate, user feedback |

## Minimum reporting

- Dataset source, licence/permission, time period and unit of analysis.
- Data dictionary and target definition.
- Missing values, duplicates, outliers and class balance.
- Train/validation/test design and random/time seed.
- Baseline model and model-selection rationale.
- Hyperparameters and reproducible environment.
- Metrics with uncertainty where possible.
- Fairness, explainability, drift and limitations.
- Human review and operational impact.

## Suggested FYP chapter structure

1. Introduction and problem statement
2. Literature review and related systems
3. Requirements and system analysis
4. Architecture and methodology
5. Implementation and interface design
6. Dataset preparation and predictive model experiments
7. Testing, results and discussion
8. Limitations, ethics, security and future work
9. Conclusion
