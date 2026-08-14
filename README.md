<div align="center">

![Insurance Cost Lab — animated project overview](./docs/assets/readme/insurance-cost-eda-ml-hero.svg)

</div>

[![Jupyter](https://img.shields.io/badge/notebook-Jupyter-f37626?logo=jupyter&logoColor=white)](./Untitled.ipynb)
[![pandas](https://img.shields.io/badge/analysis-pandas-150458?logo=pandas&logoColor=white)](./requirements.txt)
[![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-f7931e?logo=scikitlearn&logoColor=white)](./requirements.txt)

**An exploratory notebook for understanding how demographic and lifestyle features relate to recorded insurance charges.**

## Notebook path

```text
insurance.csv → data-quality checks → univariate/bivariate EDA → categorical encoding
              → standardized numeric features → regression experiments → residual interpretation
```

The work examines fields such as age, BMI, number of children, smoking status, sex, and region. Visualizations use pandas, seaborn, and matplotlib; preprocessing and modeling use scikit-learn.

## Run

```bash
git clone https://github.com/ReaperXD67/insurance-cost-eda-ml.git
cd insurance-cost-eda-ml
python -m venv .venv
pip install -r requirements.txt
jupyter notebook Untitled.ipynb
```

## Files

| File | Purpose |
|---|---|
| `insurance.csv` | Tabular source data |
| `Untitled.ipynb` | EDA, feature preparation, and model experiments |
| `requirements.txt` | Captured notebook environment |

## Responsible interpretation

This is a learning project, not a pricing engine. Observed relationships are dataset-specific and should not be interpreted as causal, actuarially fair, or suitable for decisions about a person. A real system would require provenance, leakage checks, fairness analysis, calibration, and regulated review.
