# TikTok Claim vs. Opinion Classification (Python)

This project rebuilds the Google Advanced Data Analytics TikTok scenario as an individual Python / Colab portfolio project.

The goal is to classify short-video records as **claim** or **opinion** so a review team could think about prioritizing content for human review. This is an educational scenario using a course-provided synthetic dataset. It is not real TikTok work, and it is not a production moderation system.

## Project Type / Status / Tools

| Area | Details |
| --- | --- |
| Project type | Applied machine learning classification project |
| Secondary focus | Exploratory analysis and model-evaluation reporting |
| Status | Notebook-first portfolio project |
| Main tools | Python, Google Colab, pandas, NumPy, matplotlib, seaborn, scikit-learn, XGBoost |
| Main methods | Text cleaning, feature engineering, TF-IDF, Logistic Regression, Random Forest, XGBoost, recall-focused model selection |

## Business Problem

Reported videos can arrive faster than every item can be reviewed in detail. In this scenario, the useful question is whether a model can separate claim-like videos from opinion-like videos so the review process can be prioritized.

The model is framed as **review-prioritization support**, not automatic content enforcement. A real moderation workflow would still need human review, policy context, monitoring, and validation on newer data.

## Project Objective

The objective was to build a clear end-to-end classification workflow:

- clean the synthetic course dataset
- create text, engagement, rate, and log-based features
- compare three classification models
- select a model using recall for the claim class
- evaluate the selected model on a holdout test set
- document the results with a readable report and figure set

Recall was used as the main selection metric because, in this scenario, missing a real claim is treated as worse than sending some opinion videos to review.

## Dataset and Scope

This project uses the TikTok course scenario dataset from the Google Advanced Data Analytics course. The raw CSV is not included in this repository because the dataset came from a course setting and the public redistribution permissions are not clearly documented here.

Confirmed dataset summary:

- Original size: 19,382 rows and 12 columns
- Clean size used in the project: 19,084 rows
- Missing rows dropped: 298
- Duplicate rows found: 0
- Target variable: `claim_status`
- Binary target used for modeling: `claim_binary`, where `claim = 1` and `opinion = 0`
- Main record level: one row per video

Main fields used in the workflow include video duration, transcription text, verification status, author ban status, and engagement counts such as views, likes, shares, downloads, and comments.

## My Role / Contribution

This was an individual portfolio rewrite of a Google Advanced Data Analytics course scenario. The original scenario and synthetic dataset came from the course.

In this public version, I rebuilt the workflow in Python / Colab, added text and engagement feature engineering, compared models, created static figures, and wrote the public-facing documentation and report.

## Methodology

The workflow follows a simple applied machine learning structure:

- Loaded the dataset through a Colab local upload step
- Checked schema, missing values, duplicates, and class balance
- Dropped missing rows and duplicate records
- Created the binary claim/opinion target
- Cleaned transcription text with lowercasing and punctuation removal
- Created `text_length` and `word_count`
- Created engagement-rate features such as like/view and share/view rates
- Created log-transformed engagement features
- Built TF-IDF text features for the Logistic Regression pipeline
- Compared Logistic Regression, Random Forest, and XGBoost
- Used a stratified 60/20/20 train, validation, and test split
- Selected the champion model based on validation recall
- Checked the selected model on a holdout test set

## Key Findings

- The cleaned dataset stayed close to balanced between claims and opinions.
- Claim videos tended to have longer transcription text than opinion videos.
- Engagement features showed strong separation between the two classes in this synthetic dataset.
- Logistic Regression had the highest validation recall in this portfolio rewrite.
- The selected Logistic Regression model reached `0.9974` test accuracy and `0.9948` test recall on the holdout test set.
- The final test confusion matrix showed 0 false positives and 10 false negatives.

These results should be interpreted carefully because the dataset is synthetic and educational. The high performance does not prove that the model would work in a real moderation environment.

## Visual Highlights

### Class Balance

![Class balance](outputs/figures/01_class-balance.png)

The target classes are close to balanced after cleaning.

### Engagement Patterns

![Engagement boxplots](outputs/figures/03_engagement-boxplots.png)

Views, likes, shares, and downloads show strong class separation in this scenario dataset.

### Validation Metrics

![Validation metrics by model](outputs/figures/06_validation-metrics-by-model.png)

All three models performed strongly, with Logistic Regression selected by validation recall.

### Holdout Test Confusion Matrix

![Test confusion matrix](outputs/figures/08_test-confusion-matrix-logistic-regression.png)

The confusion matrix shows strong holdout performance on the synthetic course dataset, but it should not be read as production readiness.

### Logistic Regression Coefficients

![Top coefficients](outputs/figures/10_top-coefficients-logistic-regression.png)

The coefficient chart helps explain the trained Logistic Regression model. It should be interpreted as model behavior, not causal evidence.

## Model Evaluation Note

The champion model was selected using validation recall:

- Logistic Regression validation recall: `0.9953`
- Random Forest validation recall: `0.9938`
- XGBoost validation recall: `0.9927`

Final holdout test result for Logistic Regression:

- Accuracy: `0.9974`
- Precision: `1.0000`
- Recall: `0.9948`
- F1 score: `0.9974`
- ROC AUC: `0.9997`
- Average precision: `0.9998`

The near-perfect metrics are useful for understanding the workflow, but they should be discussed with the synthetic-data context. Engagement and account-status variables may also create feature timing or leakage concerns in a real moderation workflow if those values are not available at the same decision point.

## Repository Structure

```text
.
|-- README.md
|-- data/
|   `-- README.md
|-- outputs/
|   |-- README.md
|   `-- figures/
|-- reports/
|   |-- tiktok-claim-opinion-classification-portfolio-report.pdf
|   `-- tiktok-executive-summary.png
|-- scripts/
|   |-- 01_tiktok_claim_opinion_classification.ipynb
|   |-- 02_tiktok_claim_opinion_classification.py
|   `-- README.md
|-- walkthrough/
|   `-- project-walkthrough.md
|-- archive/
|   `-- original-file-name-note.md
`-- requirements.txt
```

## How to Review This Project

This repository is best reviewed as a notebook-first portfolio analysis.

Suggested review order:

1. Read the project overview in this README.
2. Review the dataset note in `data/README.md`.
3. Open the notebook in `scripts/01_tiktok_claim_opinion_classification.ipynb`.
4. Use `scripts/02_tiktok_claim_opinion_classification.py` as a plain-code companion.
5. Review the saved figures in `outputs/figures/`.
6. Read the portfolio report in `reports/tiktok-claim-opinion-classification-portfolio-report.pdf`.

The raw CSV is not committed. To rerun the workflow, you would need your own copy of the course-provided dataset and would need to use or adapt the Colab local upload step. The dependency list in `requirements.txt` is intentionally simple and does not pin package versions.

## Limitations

- The dataset is synthetic and course-provided.
- The raw dataset is not included in the repository.
- This is not real TikTok work and does not show real stakeholder adoption.
- The model is not a production moderation system.
- The model should be treated as review-prioritization support, not automatic enforcement.
- Very high model performance should be interpreted carefully because the dataset is educational.
- Engagement and status features may need feature-timing and leakage review in a real workflow.
- No SQL, dashboard, Streamlit app, GenAI component, deployment pipeline, or MLOps workflow is included.

## Future Improvements

- Add a clearer data dictionary for the expected CSV schema.
- Add a small reproducibility note for running the notebook outside Colab.
- Add threshold analysis to show how recall and false positives change.
- Review possible leakage from engagement and account-status fields.
- Add a short false-negative review section if row-level data is available.
- Improve selected chart captions and value labels.

## Related Files

- [Notebook](scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Exported Python script](scripts/02_tiktok_claim_opinion_classification.py)
- [Scripts README](scripts/README.md)
- [Data note](data/README.md)
- [Project walkthrough](walkthrough/project-walkthrough.md)
- [Figure gallery](outputs/README.md)
- [Portfolio report PDF](reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](reports/tiktok-executive-summary.png)
- [Requirements file](requirements.txt)
- [Original file name note](archive/original-file-name-note.md)
