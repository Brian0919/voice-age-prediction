# Data

The dataset was provided by the Data Science Lab course at Politecnico di Torino.

```
data/
├── development.csv          # 2,933 labelled samples (includes the `age` column)
├── evaluation.csv           # 691 unlabelled samples
├── audios_development/      # .wav files referenced by development.csv (included)
└── audios_evaluation/       # .wav files referenced by evaluation.csv (NOT included)
```

The evaluation recordings (`audios_evaluation/`, about 300 MB) are not included, to keep the repository small. To run the whole notebook, put them in `data/audios_evaluation/`.

The `path` column in each CSV holds paths relative to this folder, for example `audios_development/1.wav`. The notebook adds `data/` to the front of these paths automatically.
