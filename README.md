# Age Prediction from Vocal Characteristics

This regression project predicts a speaker's age from a recording of their voice. It was developed for the Data Science Lab course at Politecnico di Torino.

📄 [Paper](paper/paper.pdf) · 📝 [Original course report](report/report.pdf) · 📓 [Notebook](notebooks/age_prediction.ipynb)

## Overview

1. The pipeline starts from the 17 precomputed descriptors provided with each recording (pitch, jitter, shimmer, energy, tempo, …).
2. It adds 127 extra features computed from the audio with [Librosa](https://librosa.org/): log-mel spectrogram and MFCC statistics, other spectral descriptors and the recording duration.
3. It removes redundant features with a correlation filter, using a threshold τ.
4. It trains a **Ridge regressor**, tuned with 5-fold cross-validated grid search.

| Model | Validation RMSE | Evaluation RMSE |
|---|---|---|
| Constant (mean age) | 11.95 | – |
| Gradient Boosting (untuned) | 8.95 | 9.83 |
| **Ridge, τ = 0.925** | 9.25 | **9.29** |

Gradient Boosting has the lower validation error but overfits. Ridge has almost no gap between validation and evaluation, so it was chosen as the final model.

<p align="center"><img src="report/image/threshold.png" width="520" alt="Validation RMSE vs correlation threshold"></p>

## Repository structure

```
data/        dataset (not included, see data/README.md)
notebooks/   full pipeline: EDA, feature extraction, models
paper/       improved paper (IEEE format): LaTeX, BibTeX, PDF
report/      original course report and figures
results/     prediction CSVs written by the notebook
```

## Usage

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook notebooks/age_prediction.ipynb
```

Before running the notebook, put the dataset in `data/` as described in [`data/README.md`](data/README.md). To build the paper, run `latexmk -pdf main.tex` inside `paper/`.

## Authors

Andrea Spinnicchia · Brian Facundo Morales Condorpocco. Released under the [MIT License](LICENSE).
