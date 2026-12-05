# Age Prediction from Vocal Characteristics

Predicting a speaker's age from a recording of their voice. This is a regression project for the **Data Science Lab** course at **Politecnico di Torino**.

The pipeline combines the provided acoustic and linguistic features (pitch, jitter, shimmer, energy, tempo, …) with extra features extracted from the raw audio using [Librosa](https://librosa.org/), such as log-mel spectrogram statistics and MFCCs. It then selects features by correlation and trains a **Ridge regressor** tuned with grid search. Models are scored with **Root Mean Square Error (RMSE)**.

📄 **Full report:** [`report/report.pdf`](report/report.pdf)
📓 **Code:** [`notebooks/age_prediction.ipynb`](notebooks/age_prediction.ipynb)

---

## Results

| Model | RMSE (validation) | RMSE (test / leaderboard) |
|---|---|---|
| Gradient Boosting Regressor (all features) | 8.975 | 9.832 |
| **Ridge Regressor (selected features)** | **9.249** | **9.285** |

Gradient Boosting had the best validation score but overfit, so its test error was much higher. Ridge's L2 regularization gave nearly the same RMSE on the validation and test sets, so it was chosen as the final model.

**Final configuration:** correlation threshold = 92.5%, `alpha=3`, `fit_intercept=True`, `solver='sparse_cg'`.

<p align="center">
  <img src="report/image/threshold.png" width="600" alt="Validation RMSE for different correlation thresholds">
  <br><em>Validation RMSE as a function of the feature-correlation threshold</em>
</p>

---

## Dataset

- **3,624** spoken-sentence recordings, sampled at 22,050 Hz
  - **Development set:** 2,933 samples, labelled with the speaker's age
  - **Evaluation set:** 691 unlabelled samples, scored on the course leaderboard
- Tabular features: `gender`, `ethnicity`, `mean_pitch`, `max_pitch`, `min_pitch`, `jitter`, `shimmer`, `energy`, `zcr_mean`, `spectral_centroid_mean`, `tempo`, `hnr`, `num_words`, `num_characters`, `num_pauses`, `silence_duration`, plus the path to the `.wav` file.

<p align="center">
  <img src="report/image/age_histogram.png" width="600" alt="Age distribution in the development set">
</p>

> The dataset was provided by the course and is **not included** in this repository. See [`data/README.md`](data/README.md) for where to put the files.

---

## Approach

1. **Cleaning**
   - Drop age outliers (keep only speakers aged 15–84).
   - Fix the `famale` → `female` typo in the evaluation set.
   - Turn `tempo` from a string such as `"[123.04]"` into a float.
2. **Removing features**
   - `ethnicity`: many rare values, so it is unlikely to generalize.
   - `sampling_rate`: the same value for every sample.
   - `num_words` and `num_pauses`: highly correlated with `num_characters`.
   - `silence_duration`: nearly the same as the extracted `duration`.
   - `hnr`
3. **Extracting features from audio with Librosa**
   - Mean and standard deviation of a 20-band log-mel spectrogram.
   - Mean and standard deviation of 40 MFCCs.
   - Mean and standard deviation of spectral bandwidth, spectral contrast and chroma.
   - Recording duration.
4. **Selecting features by correlation:** for every pair of features whose Pearson |r| is above a threshold, drop one of the two. The threshold was tuned between 0.70 and 1.00.
5. **Modelling:** a scikit-learn pipeline (`OneHotEncoder` for gender, `StandardScaler` for the numeric features, then `Ridge`), tuned with `GridSearchCV` using 5-fold cross-validation.

| Hyperparameter | Values searched |
|---|---|
| `alpha` | 0.5, 1, 1.5, 2, 3, 4, 5, 10, 15, 20, 30, 100 |
| `fit_intercept` | True, False |
| `solver` | auto, svd, cholesky, lsqr, sparse_cg, sag |

<p align="center">
  <img src="report/image/spectrogram2.png" width="45%" alt="Log-mel spectrogram">
  <img src="report/image/mfcc2.png" width="45%" alt="MFCCs">
</p>

---

## Repository structure

```
.
├── data/                      # dataset goes here (not tracked, see data/README.md)
├── notebooks/
│   └── age_prediction.ipynb   # full pipeline: EDA, feature extraction, modelling
├── report/
│   ├── main.tex               # LaTeX source of the report
│   ├── report.pdf             # compiled report
│   └── image/                 # figures used in the report and in this README
├── results/                   # submission CSVs written by the notebook
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Getting started

```bash
git clone https://github.com/Brian0919/voice-age-prediction.git
cd voice-age-prediction
```

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Put the dataset in `data/` (see [`data/README.md`](data/README.md)), then start Jupyter:

```bash
jupyter notebook notebooks/age_prediction.ipynb
```

Run all the cells. The prediction files (`Id`, `Predicted`) are written to `results/`.

> ⏱️ Extracting the Librosa features from all 3,624 recordings takes a few minutes.

### Building the report

```bash
cd report && latexmk -pdf main.tex
```

---

## Authors

- **Andrea Spinnicchia**
- **Brian Facundo Morales Condorpocco**

Politecnico di Torino, Data Science Lab: Process and Methods.

## References

- B. McFee et al., *librosa: Audio and Music Signal Analysis in Python*, Proc. of the 14th Python in Science Conference, 2015.
