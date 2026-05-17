# Outputs and Figure Gallery

This folder keeps the selected static figures from the public portfolio version of the project.

The figures support the main story: the dataset is close to balanced, engagement and text features show useful patterns, and Logistic Regression was selected based on validation recall. The results should still be interpreted with the synthetic course-data limitation.

## Figure List

### 01. Class Balance

![Class balance](figures/01_class-balance.png)

Shows that the cleaned claim/opinion target is close to balanced.

### 02. Distribution of Transcription Length

![Transcription length](figures/02_transcription-length-distribution.png)

Shows that claim videos tend to have longer transcription text than opinion videos in this dataset.

### 03. Engagement Boxplots

![Engagement boxplots](figures/03_engagement-boxplots.png)

Shows strong differences in views, likes, shares, and downloads between claim and opinion records. These features should be reviewed for timing and leakage risk in any real workflow.

### 04. Status Patterns by Class

![Status patterns](figures/04_status-patterns-by-class.png)

Shows how verification and author ban status differ by class in the course scenario data. These fields are useful for the portfolio analysis, but they may not be appropriate in a real prediction setting without checking when the information becomes available.

### 05. Correlation Heatmap

![Correlation heatmap](figures/05_correlation-heatmap.png)

Shows strong relationships among engagement features and the claim label. This is descriptive evidence, not causal evidence.

### 06. Validation Metrics by Model

![Validation metrics](figures/06_validation-metrics-by-model.png)

Compares Logistic Regression, Random Forest, and XGBoost on validation metrics.

### 07. Validation Confusion Matrices

![Validation confusion matrices](figures/07_validation-confusion-matrices.png)

Shows validation confusion matrices for the three tuned models.

### 08. Champion Model Test Confusion Matrix

![Test confusion matrix](figures/08_test-confusion-matrix-logistic-regression.png)

Shows the final holdout test confusion matrix for the selected Logistic Regression model.

### 09. ROC and Precision-Recall Curves

![ROC and PR curves](figures/09_roc-and-pr-curves-logistic-regression.png)

Shows very strong ranking performance for the selected model on the holdout test set. This should be interpreted carefully because the dataset is synthetic and educational.

### 10. Top Coefficients of the Champion Model

![Top coefficients](figures/10_top-coefficients-logistic-regression.png)

Shows the largest positive and negative coefficients from the trained Logistic Regression model. Coefficient direction explains model behavior, not causality.

## Report Summary Figure

The standalone executive summary image is stored here:

- [../reports/tiktok-executive-summary.png](../reports/tiktok-executive-summary.png)

## Notes

- These are curated portfolio outputs, not a deployed dashboard.
- The repository does not currently document every export command that produced the committed image files.
- The raw dataset is not included, so figures are mainly preserved for review of the completed analysis.
