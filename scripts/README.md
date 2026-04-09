# Scripts

This folder keeps the main workflow files for the project.

## Files

- [01_tiktok_claim_opinion_classification.ipynb](01_tiktok_claim_opinion_classification.ipynb)  
  Main notebook version. This is the primary runnable artifact and the easiest file to read if you want the full step-by-step workflow.

- [02_tiktok_claim_opinion_classification.py](02_tiktok_claim_opinion_classification.py)  
  Exported Python companion from the Colab workflow. It is kept as a code record of the same project, not as a fully standalone local script.

## What is inside

The workflow includes:
- data loading
- missing value and duplicate checks
- text cleaning
- feature engineering
- EDA
- TF-IDF setup
- Logistic Regression
- Random Forest
- XGBoost
- validation comparison
- final test evaluation

## Suggested reading order

1. [Project walkthrough](../walkthrough/project-walkthrough.md)
2. [Notebook](01_tiktok_claim_opinion_classification.ipynb)
3. [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)

## Note

The notebook is the cleaner public-facing version.  
The main runnable path is still notebook-first and Colab-centered.  
The `.py` file is kept here as the plain script record of the same workflow.
