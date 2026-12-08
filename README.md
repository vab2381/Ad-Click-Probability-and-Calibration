# Predicting and Calibrating Ad Clicks

[Русская версия](README_RU.md) · [Russian notebook](ad_click_probability_modeling_RU.ipynb) · [English notebook](ad_click_probability_modeling_EN.ipynb)

## Business objective

The project estimates click probabilities to rank advertising impressions and inform bidding decisions. It evaluates ranking quality and calibration separately. Ranking measures how well the model prioritizes likely clicks, while calibration checks how closely predicted probabilities correspond to observed click rates.

## Machine learning task

This is binary impression classification. PR-AUC measures ranking under class imbalance, while Brier score and log loss assess probability quality.

## Data and evaluation design

The sample covers **50,000 impressions** and **34 features**, with clicks on approximately **17%** of observations. The observation unit is an impression. Preparation examines missing fields, categorical variables, and feature distributions. Parameters are compared by PR-AUC on **five stratified folds** within the training data. Calibration is assessed separately from model selection and final testing.

## Experiments

1. **Baselines.** A dummy classifier provides a reference near the click prevalence. Logistic regression and LinearSVC are evaluated with preprocessing pipelines.
2. **Selection and regularization.** Feature selection and parameter grids are evaluated. The reduced feature set does not consistently improve PR-AUC, so the selected model uses all features. Logistic regression coefficients are reviewed for interpretation.
3. **Probability checks.** Raw scores and isotonic probabilities from the same estimator are compared. Average Brier score and log loss show no material gain, so the raw probabilities are retained. The calibration comparison and overall test result are separate evaluation outputs.

## Results

The final **logistic regression** with all features and **C = 0.1** reached test **PR-AUC of about 0.346**, compared with roughly 0.17 for the dummy reference. At the default 0.5 threshold, saved test precision is roughly 0.65 and recall is about 0.05. That operating point has low coverage and should not be carried automatically into a bidding policy.

| Evaluation | Result |
| --- | ---: |
| Test PR-AUC | **≈ 0.346** |
| Test Brier score | ≈ 0.130 |
| Test log loss | ≈ 0.420 |
| PR-AUC in separate calibration comparison, raw / isotonic | 0.3373 / 0.3335 |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Calibration curve for the click model](results.png)

## Interpretation

PR-AUC describes click ranking under the observed class mix. The appropriate operating point depends on budget, cost per impression, and later evaluation of campaign outcomes. Impression-level source data are excluded.

**Tools.** pandas, scikit-learn, category_encoders, and NumPy.

## Project materials

- [English notebook](ad_click_probability_modeling_EN.ipynb)
