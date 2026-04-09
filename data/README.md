# Data Note

## Dataset used in this project

This project uses the **TikTok course scenario dataset** from the Google Advanced Data Analytics course.

In the project files and report, the dataset is described as:
- a **TikTok course scenario dataset**
- a **course-provided synthetic dataset**

## Why the raw CSV is not included here

I do not publicly redistribute the raw `tiktok_dataset.csv` file in this repository.

The main reason is that this dataset came from a course project setting, and I do not want to assume that public redistribution is allowed without a clear license note.

## What the repo still shows clearly

The full workflow is still shown in:
- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb) - primary runnable artifact
- [Python script](../scripts/02_tiktok_claim_opinion_classification.py) - exported companion code view

Both files show the full preprocessing, feature engineering, model comparison, and evaluation steps.

## If you want to reproduce the project

Use your own local copy of the course-provided dataset and start from the notebook-first workflow.

In my Colab version, the file is loaded from a local upload step.
If you rerun the project in a different environment, you would need to adapt that input step.

The feature engineering here also reflects the assumptions of the course scenario dataset used in the original project workflow.

## Dataset summary

- Original size: 19,382 rows, 12 columns
- Clean size used in the project: 19,084 rows
- Missing rows dropped: 298
- Duplicate rows found: 0

## Important note

This is an educational synthetic dataset used for a course scenario.  
This repository is a public portfolio rewrite of that scenario.
