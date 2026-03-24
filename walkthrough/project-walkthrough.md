# Project Walkthrough

## 1. Project overview

This project is my public portfolio rewrite of the Google ADA TikTok scenario.

The main task was to classify short videos as either **claim** or **opinion** in a moderation support setting.  
The idea is simple: if a model can separate claim-based videos from opinion videos, it can help support faster review prioritization.

Useful files:
- [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](../reports/tiktok-executive-summary.png)
- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Python script](../scripts/02_tiktok_claim_opinion_classification.py)
- [Data note](../data/README.md)

## 2. Business problem

Reported videos can arrive too quickly for full manual review.  
In this scenario, missing a real claim is worse than sending some opinion videos to review.

Because of that, I used **recall** as the main model selection metric.

## 3. Dataset

This project uses the TikTok course scenario dataset from the Google Advanced Data Analytics course.

I describe it as a **course-provided synthetic dataset**.  
I do not publicly redistribute the raw CSV in this repo.

See the full note here:
- [data/README.md](../data/README.md)

## 4. Data preparation

The main cleaning steps were:
- drop missing rows
- check duplicates
- create a binary target
- clean the transcription text
- create text length and word count
- create rate-based engagement features
- create log-transformed engagement features

Selected source file:
- [02_tiktok_claim_opinion_classification.py](../scripts/02_tiktok_claim_opinion_classification.py)

## 5. Main feature groups

I used four main feature groups:

- **Text features**  
  cleaned transcription text, TF-IDF features, text length, word count

- **Engagement features**  
  views, likes, shares, downloads, comments, plus log versions

- **Rate features**  
  like/view, share/view, download/view, comment/view

- **Category features**  
  verified status and author ban status

## 6. EDA highlights

### Class balance
![Class balance](../outputs/figures/01_class-balance.png)

The cleaned data stayed close to balanced, so the model was not winning because of class imbalance alone.

### Transcription length
![Transcription length](../outputs/figures/02_transcription-length-distribution.png)

Claim videos tended to have longer transcriptions than opinion videos.

### Engagement boxplots
![Engagement boxplots](../outputs/figures/03_engagement-boxplots.png)

Views, likes, shares, and downloads separated the two classes very strongly.

### Status patterns
![Status patterns](../outputs/figures/04_status-patterns-by-class.png)

In this scenario dataset, opinion videos appeared more often in verified and active groups, while claim videos appeared more often under review or banned.

### Correlation heatmap
![Correlation heatmap](../outputs/figures/05_correlation-heatmap.png)

Engagement features and their log versions had strong positive relationships with the claim label.

## 7. Models compared

I compared three models:
- Logistic Regression
- Random Forest
- XGBoost

The setup was:
- stratified 60/20/20 split
- validation recall for model selection
- final holdout test check for the champion model

### Validation metrics
![Validation metrics](../outputs/figures/06_validation-metrics-by-model.png)

### Validation confusion matrices
![Validation confusion matrices](../outputs/figures/07_validation-confusion-matrices.png)

The difference was small, but logistic regression had the highest validation recall in my rewritten version.

## 8. Final result

The champion model was **Logistic Regression**.

### Final test confusion matrix
![Test confusion matrix](../outputs/figures/08_test-confusion-matrix-logistic-regression.png)

Final test result:
- accuracy: 0.9974
- recall: 0.9948
- precision: 1.0000
- false positives: 0
- false negatives: 10

### ROC and precision-recall curves
![ROC and PR curves](../outputs/figures/09_roc-and-pr-curves-logistic-regression.png)

The model also stayed very strong on ranking-based metrics.

### Top coefficients
![Top coefficients](../outputs/figures/10_top-coefficients-logistic-regression.png)

This coefficient view shows that both TF-IDF text terms and log engagement features contributed to the final decision boundary.

## 9. What changed from the course example

This public version is not just a copy of the original course notebook.

I changed or added:
- my own Colab workflow
- local file upload
- extra EDA charts
- rate and log engagement features
- a text + metadata baseline
- a full model comparison table
- a cleaner PDF report and summary image

## 10. What I would say in an interview

Simple version:

I rebuilt a TikTok moderation case study into my own end-to-end classification project.  
I cleaned the data, created text and engagement features, compared three models, and found that logistic regression gave the best recall after adding TF-IDF features.  
The result was strong, but I would still treat it as a synthetic educational case, not as proof of production readiness.

## 11. Final files to check

- [Portfolio report PDF](../reports/tiktok-claim-opinion-classification-portfolio-report.pdf)
- [Executive summary image](../reports/tiktok-executive-summary.png)
- [Notebook](../scripts/01_tiktok_claim_opinion_classification.ipynb)
- [Python script](../scripts/02_tiktok_claim_opinion_classification.py)
- [Figure gallery](../outputs/README.md)