# Data Note

This folder documents the dataset used by the project. The raw dataset is not included in this public repository.

## Dataset Used

The project uses the TikTok course scenario dataset from the Google Advanced Data Analytics course. In the repository documentation, it is described as a course-provided synthetic dataset.

This project should be read as an educational portfolio rewrite, not as analysis of real TikTok operational data.

## Why the Raw CSV Is Not Included

The raw `tiktok_dataset.csv` file is not publicly redistributed here because it came from a course project setting, and this repository does not include a clear license allowing public redistribution.

The full workflow is still visible in:

- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Exported Python script](../scripts/02_tiktok_claim_opinion_classification.py)

## Dataset Summary

Confirmed from the notebook and project report:

- Original size: 19,382 rows and 12 columns
- Clean size used in the project: 19,084 rows
- Missing rows dropped: 298
- Duplicate rows found: 0
- Target column: `claim_status`
- Modeling target: `claim_binary`
- Target mapping: `claim = 1`, `opinion = 0`
- Record level: one row per video

Main fields used in the analysis include video duration, video transcription text, account status fields, and engagement counts such as views, likes, shares, downloads, and comments.

## Reproducibility Notes

To rerun the notebook, a reviewer would need their own local copy of the course-provided CSV. The current notebook uses a Colab local upload step, so running it outside Colab would require adapting the input step.

The feature engineering in this project reflects the assumptions of the course scenario dataset. In a real moderation workflow, engagement counts and account-status fields would need to be checked carefully for feature timing and leakage risk.

## Scope Limitations

- The dataset is synthetic and educational.
- The raw CSV is not committed to the repository.
- The project does not confirm real TikTok stakeholder use.
- The model results should not be treated as production moderation evidence.
