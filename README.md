# TikTok Claim vs. Opinion Classification (Python)

This repository is my public portfolio rewrite of the Google Advanced Data Analytics TikTok scenario.

I rebuilt the project in Google Colab, cleaned the course-provided synthetic dataset, created text and engagement features, and compared three classification models for a claim vs. opinion task.

This is a learning and portfolio project based on an educational scenario.  
It is not work completed for TikTok.

## Project links

- [Portfolio report (PDF)](reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](reports/tiktok-executive-summary.png)
- [Project walkthrough](walkthrough/project-walkthrough.md)
- [Notebook](scripts/01_tiktok_claim_opinion_classification.ipynb) - primary runnable artifact
- [Python script](scripts/02_tiktok_claim_opinion_classification.py) - exported Colab companion
- [Data note](data/README.md)
- [Figure gallery](outputs/README.md)

This repo is notebook-first.  
The main runnable path is the Colab notebook, and the `.py` file is kept as an exported code record of the same workflow.

## Project overview

Reported videos can arrive too quickly for full manual review.  
In this moderation scenario, the goal is to classify videos as **claim** or **opinion** so the review process can be prioritized more efficiently.

In my public rewrite, I kept the course scenario but rebuilt the workflow in my own way:
- local file upload in Colab
- cleaned text and basic feature engineering
- rate and log engagement features
- TF-IDF text features
- three-model comparison
- validation recall as the main selection metric
- a cleaner portfolio report and figure set

## Main result

- Champion model: **Logistic Regression**
- Validation recall: **0.9953**
- Test accuracy: **0.9974**
- Test recall: **0.9948**
- Test false positives: **0**
- Test false negatives: **10**

## Selected supporting visuals

### Class balance
![Class balance](outputs/figures/01_class-balance.png)

### Transcription length
![Transcription length](outputs/figures/02_transcription-length-distribution.png)

### Engagement boxplots
![Engagement boxplots](outputs/figures/03_engagement-boxplots.png)

### Status patterns by class
![Status patterns](outputs/figures/04_status-patterns-by-class.png)

### Validation metrics
![Validation metrics](outputs/figures/06_validation-metrics-by-model.png)

### Validation confusion matrices
![Validation confusion matrices](outputs/figures/07_validation-confusion-matrices.png)

### Final test confusion matrix
![Test confusion matrix](outputs/figures/08_test-confusion-matrix-logistic-regression.png)

### Top coefficients
![Top coefficients](outputs/figures/10_top-coefficients-logistic-regression.png)

## Dataset note

This project uses the **TikTok course scenario dataset** provided in the Google Advanced Data Analytics course.  
The dataset is described in this repository as a **course-provided synthetic dataset**.

I do not publicly redistribute the raw CSV in this repo.  
Please see [data/README.md](data/README.md) for the dataset note and reproduction guidance.

The current public workflow is still centered on the Colab notebook and its local upload step.  
If you rerun it outside that setup, you would need your own copy of the dataset and would need to adapt the input step.

## Tools used

- Python
- Google Colab
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- XGBoost
- TF-IDF

## Methods used

- data cleaning
- feature engineering
- text preprocessing
- TF-IDF vectorization
- Logistic Regression
- Random Forest
- XGBoost
- stratified train / validation / test split
- recall-based model selection

## Contribution note

This is an **individual portfolio rewrite**.

The original business scenario and synthetic dataset came from the Google ADA course.  
The public rewrite, Colab workflow, feature engineering, model comparison, figures, and report in this repository are my own portfolio version.

## What this project shows

- I can turn a course scenario into a cleaner portfolio project.
- I can connect EDA, feature engineering, and model selection in one story.
- I can keep the explanation simple enough for non-technical readers.
- I can show strong results without overselling the dataset.

## Limitation

The performance is very strong on this dataset, but this is still a structured synthetic educational dataset.  
I would treat this as a strong learning case, not as proof of production readiness.

## Reference

This project is based on the Google Advanced Data Analytics TikTok scenario and rewritten for my own public portfolio use.
