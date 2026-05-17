# Scripts

This folder contains the main analysis workflow files.

## Files

- [01_tiktok_claim_opinion_classification.ipynb](01_tiktok_claim_opinion_classification.ipynb)  
  Main notebook version and primary project artifact.

- [02_tiktok_claim_opinion_classification.py](02_tiktok_claim_opinion_classification.py)  
  Exported Python companion from the Colab notebook. It is useful for reviewing the code in plain text, but it is not intended as a fully standalone local script.

## Workflow Covered

The notebook and script show the same main workflow:

- Colab local upload of the dataset
- schema, missing-value, duplicate, and class-balance checks
- missing-row removal and duplicate handling
- text cleaning
- text-length and word-count features
- engagement-rate and log engagement features
- TF-IDF text features
- Logistic Regression, Random Forest, and XGBoost model comparison
- validation recall model selection
- holdout test evaluation
- confusion matrix, ROC / PR, and coefficient visuals

## Review Notes

The raw CSV is not included in the repository. To rerun the notebook, use your own local copy of the course-provided dataset and follow or adapt the Colab upload step.

For a quick review, start with the root README and walkthrough, then open the notebook for the full executed workflow.

Suggested reading order:

1. [Root README](../README.md)
2. [Project walkthrough](../walkthrough/project-walkthrough.md)
3. [Notebook](01_tiktok_claim_opinion_classification.ipynb)
4. [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
