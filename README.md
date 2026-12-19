# Indian Audience Behaviour Modeling

Can publication-time features predict relative popularity among videos already observed on India's YouTube trending list?

## Data and method
- Source: [Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new), India CSV.
- 37,352 raw observations; 16,305 unique valid videos after cleaning.
- Outcome: views at first recorded trending appearance above the training-set 75th percentile (323,839 views).
- Temporal holdout: cutoff 2018-04-24, 12,880 training and 3,305 test videos; unavailable historical outcomes purged.
- Features: title structure, category, publication hour (IST), weekday. No engagement or outcome variables are model inputs.

## Results
| Model | ROC-AUC | Average precision | Brier score |
|---|---:|---:|---:|
| Historical prevalence | 0.500 | 0.328 | 0.227 |
| Logistic regression | 0.718 | 0.566 | 0.193 |
| Random forest | 0.789 | 0.664 | 0.173 |
| Category-only baseline | 0.653 | 0.456 | 0.206 |

Logistic regression vs category-only ROC-AUC difference: +0.065, approximate 95% channel-cluster bootstrap interval [+0.032, +0.101].

The logistic model improved ranking over the category-only baseline in this holdout, with a positive approximate clustered confidence interval.

![Calibration](results/calibration_curve.png)
![Model comparison](results/model_comparison.png)

## Limitations
- Historical trending-only sample, not all uploads or a representative sample of viewers.
- Views are measured at different ages and exposure levels; no fixed prediction horizon.
- Creator history, thumbnails, recommendation exposure, and language are not explicitly modeled.
- Observational associations are not causal. Channel overlap and historical drift constrain generalization.
- The bootstrap interval is conditional on fitted models and the observed test period.

## Reproduce
Download INvideos.csv from Kaggle and open the notebook in Google Colab. Upload the CSV when prompted and run all cells. For local use, install requirements.txt and place the CSV beside the notebook.

## Acknowledgment
Notebook scaffold prepared with AI assistance; review, verify and add your own findings before submission.
