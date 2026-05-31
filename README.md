# UCI Spambase — PCA Dimensionality Pipeline

Email Security: Principal Component Analysis feature compression before classification/regression on the UCI Spambase dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.8925, f1=0.8916 |
| RandomForest | accuracy=0.911, f1=0.9109 |
| ExtraTrees | accuracy=0.9186, f1=0.9185 |
| HistGradientBoosting | accuracy=0.9121, f1=0.9122 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-05-12`) represent a synthetic retrospective demonstration timeline.
