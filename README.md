# AutoML Intelligence Dashboard

A Streamlit AutoML dashboard for tabular CSV and Excel datasets.

## Included features
- CSV / Excel upload and dataset preview
- Missing-value, duplicate, datatype, and column profiling
- Classification / regression task detection
- Numeric imputation and scaling; categorical imputation and one-hot encoding
- Multiple baseline and machine-learning models
- Model comparison and best-model selection
- Confusion matrix, ROC (binary classification), regression diagnostics
- Feature importance where supported by the selected estimator
- Single-row prediction interface
- Downloadable text report

## Setup (Windows)
Use Python 3.10–3.12 for the broadest compatibility with the scientific Python stack.

```powershell
py -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run app.py
```

If you already have a compatible Python environment, you can install the dependencies directly:

```powershell
python -m pip install -r requirements.txt
streamlit run app.py
```

## Project structure

```text
AI-Analysis-System-main/
├── app.py
├── requirements.txt
├── README.md
└── modules/
    ├── __init__.py
    ├── data_loader.py
    ├── data_analyzer.py
    ├── problem_detector.py
    ├── preprocessing.py
    ├── model_trainer.py
    ├── evaluator.py
    ├── visualizer.py
    ├── predictor.py
    └── report.py
```

## Notes
This is a portfolio AutoML MVP for ordinary tabular datasets. It is not a guarantee that every dataset can be modeled automatically. Time-series validation, leakage detection, advanced class-imbalance handling, hyperparameter optimization, high-cardinality feature strategies, and production security are not included.
