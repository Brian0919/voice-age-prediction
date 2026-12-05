# Data

The dataset was provided by the Data Science Lab course at Politecnico di Torino and is **not included** in this repository.

Put the files here with this layout:

```
data/
├── development.csv          # 2,933 labelled samples (includes the `age` column)
├── evaluation.csv           # 691 unlabelled samples
├── audios_development/      # .wav files referenced by development.csv
│   ├── 1.wav
│   └── ...
└── audios_evaluation/       # .wav files referenced by evaluation.csv
    └── ...
```

The `path` column in each CSV holds paths relative to this folder, for example `audios_development/1.wav`. The notebook adds `data/` to the front of these paths automatically.
