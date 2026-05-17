# Project Walkthrough

This walkthrough explains the main project flow behind the TikTok Claim vs. Opinion Classification repository.

## Project Overview

This project is an individual portfolio rewrite of the Google Advanced Data Analytics TikTok scenario. The task is to classify short-video records as either **claim** or **opinion** in a content-review prioritization setting.

The project is best understood as an educational applied machine learning workflow. It is not real TikTok work and it is not a production moderation system.

Useful files:

- [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](../reports/tiktok-executive-summary.png)
- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Exported Python script](../scripts/02_tiktok_claim_opinion_classification.py)
- [Data note](../data/README.md)

## Business Problem

Reported videos can arrive faster than every item can be reviewed in detail. In this scenario, classifying videos as claims or opinions can support triage thinking by helping reviewers prioritize content that may need closer attention.

The model is framed as review-prioritization support. It should not be interpreted as automatic content enforcement.

Because missing a claim is treated as the larger risk in this scenario, validation recall for the claim class was used as the main model-selection metric.

## Dataset and Scope

The project uses the TikTok course scenario dataset from the Google Advanced Data Analytics course. The dataset is described in this repository as a course-provided synthetic dataset.

The raw CSV is not publicly redistributed in this repository. See the full note here:

- [Data README](../data/README.md)

Confirmed dataset summary:

- Original size: 19,382 rows and 12 columns
- Clean size used in the project: 19,084 rows
- Missing rows dropped: 298
- Duplicate rows found: 0
- Target column: `claim_status`
- Modeling target: `claim_binary`, where `claim = 1` and `opinion = 0`

## Data Preparation

The main preparation steps were:

- drop missing rows
- check duplicates
- map the claim/opinion label to a binary target
- clean transcription text
- create text length and word count
- create rate-based engagement features
- create log-transformed engagement features

Selected source file:

- [02_tiktok_claim_opinion_classification.py](../scripts/02_tiktok_claim_opinion_classification.py)

## Feature Groups

The project uses four main feature groups:

- Text features: cleaned transcription text, TF-IDF features, text length, and word count
- Engagement features: views, likes, shares, downloads, comments, and log versions
- Rate features: like/view, share/view, download/view, and comment/view rates
- Category features: verified status and author ban status

Engagement and status variables are useful in this educational dataset, but they would need timing and leakage review before being used in a real moderation workflow.

## EDA Highlights

### Class Balance

![Class balance](../outputs/figures/01_class-balance.png)

The cleaned data stayed close to balanced, so the model results are not explained by a highly imbalanced target.

### Transcription Length

![Transcription length](../outputs/figures/02_transcription-length-distribution.png)

Claim videos tended to have longer transcriptions than opinion videos.

### Engagement Boxplots

![Engagement boxplots](../outputs/figures/03_engagement-boxplots.png)

Views, likes, shares, and downloads separated the two classes strongly in the synthetic course dataset.

### Status Patterns

![Status patterns](../outputs/figures/04_status-patterns-by-class.png)

The status patterns show differences by claim/opinion class. In a real workflow, these fields would need review to confirm that they are available at the intended prediction time.

### Correlation Heatmap

![Correlation heatmap](../outputs/figures/05_correlation-heatmap.png)

Engagement features and their log versions had strong positive relationships with the claim label. This is descriptive evidence, not causal evidence.

## Modeling Approach

The project compares three models:

- Logistic Regression with TF-IDF text features and metadata
- Random Forest with structured features
- XGBoost with structured features

The setup was:

- stratified 60/20/20 train, validation, and test split
- validation recall for model selection
- holdout test evaluation for the selected model

### Validation Metrics

![Validation metrics](../outputs/figures/06_validation-metrics-by-model.png)

The difference between models was small, but Logistic Regression had the highest validation recall in this rewritten version.

### Validation Confusion Matrices

![Validation confusion matrices](../outputs/figures/07_validation-confusion-matrices.png)

The validation confusion matrices support the recall-focused model selection.

## Final Result

The champion model was **Logistic Regression**.

### Final Test Confusion Matrix

![Test confusion matrix](../outputs/figures/08_test-confusion-matrix-logistic-regression.png)

Final holdout test result:

- Accuracy: `0.9974`
- Precision: `1.0000`
- Recall: `0.9948`
- F1 score: `0.9974`
- False positives: `0`
- False negatives: `10`

The result is strong for this dataset, but it should be interpreted carefully because the dataset is synthetic and educational.

### ROC and Precision-Recall Curves

![ROC and PR curves](../outputs/figures/09_roc-and-pr-curves-logistic-regression.png)

The selected model also showed very strong ranking performance on the holdout test set.

### Top Coefficients

![Top coefficients](../outputs/figures/10_top-coefficients-logistic-regression.png)

The coefficient view shows that both TF-IDF text terms and log engagement features contributed to the trained Logistic Regression model. This explains model behavior, not causal relationships.

## What Changed From the Course Scenario

This public version is a portfolio rewrite rather than a direct copy of the original course notebook.

I changed or added:

- my own Colab workflow
- local file upload
- additional EDA charts
- rate and log engagement features
- a text + metadata Logistic Regression baseline
- a model comparison table
- a cleaner public report and summary image

## Limitations

- The dataset is synthetic and course-provided.
- The raw CSV is not included in this repository.
- The project does not represent real TikTok work.
- The model is not a production moderation system.
- Very high performance should be interpreted carefully.
- Engagement and account-status fields may create timing or leakage concerns in a real workflow.
- The project does not include SQL, a dashboard, a deployed app, GenAI, or an MLOps pipeline.

## Related Files

- [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](../reports/tiktok-executive-summary.png)
- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Exported Python script](../scripts/02_tiktok_claim_opinion_classification.py)
- [Figure gallery](../outputs/README.md)
