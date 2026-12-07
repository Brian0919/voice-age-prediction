# Age Prediction from Vocal Characteristics

This regression project predicts a speaker's age from a recording of their voice. It was developed for the Data Science Lab course at Politecnico di Torino.

[course report](report/report.pdf) · [Notebook](notebooks/age_prediction.ipynb)

## Overview

1. The pipeline cleans the provided acoustic and linguistic features (pitch, jitter, shimmer, energy, tempo, …) and removes redundant ones.
2. It adds features computed from the audio with [Librosa](https://librosa.org/): log-mel spectrogram statistics (20 bands), 40 MFCCs, other spectral descriptors and the recording duration.
3. It removes highly correlated features with a Pearson correlation threshold.
4. It trains a **Ridge regressor**, tuned with 5-fold cross-validated grid search.

| Model | Validation RMSE | Test RMSE |
|---|---|---|
| Gradient Boosting Regressor | 8.975 | 9.832 |
| **Ridge Regressor** | 9.249 | **9.285** |

Gradient Boosting has the lower validation error but overfits on the test set, so Ridge was chosen as the final model. Its configuration is a correlation threshold of 92.5%, `alpha=3`, `fit_intercept=True` and `solver='sparse_cg'`.

<p align="center"><img src="report/image/threshold.png" width="520" alt="RMSE for different correlation thresholds"></p>

## Repository structure

```
data/        development/evaluation CSVs and development audio (see data/README.md)
notebooks/   full pipeline: EDA, feature extraction, models
report/      project report (LaTeX source, PDF, figures)
results/     prediction CSVs (class_best_ridge.csv = final submission)
```

## Usage

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook notebooks/age_prediction.ipynb
```

The evaluation audio is not included in this repository. See [`data/README.md`](data/README.md) for where to put it before running the whole notebook.

## Authors

Andrea Spinnicchia · Brian Facundo Morales Condorpocco. Released under the [MIT License](LICENSE).
