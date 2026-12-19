# ml-casebook

My machine learning projects in one place, from linear regression and classification to training LLMs. Each project has its write-up and code in its own folder.

## Case index

| Number | Case | Problem type | Method | Data | Status | Key lesson |
|---|---|---|---|---|---|---|
| 001 | [House price prediction](001-linear-regression-house-price/) | Regression | Linear regression. Batch gradient descent written by hand in NumPy. | `house_train_scaled.csv`: 800 rows, 5 features | TODO | TODO |
| 002 | [Obesity prediction](002-linear-classification-obesity/) | Binary classification | Linear classifier. Weights set by hand with sliders so far. Gradient descent loop not finished. | A 10-person sample typed into the notebook. `obesity_train_scaled.csv`: 800 rows, 2 features | TODO | TODO |

## How this repo is organized

- Case folders are named `NNN-<method>-<problem>`. Example: `001-linear-regression-house-price`.
- Notebooks inside a case are numbered by stage: `01_`, `02_`, `03_`.
- Each case has its own `README.md`.
- Data stays out of git. Notebooks read data from `~/workspace/ai/datasets`.
- The MLflow experiment name matches the case folder name.

## Setup

Strip notebook outputs before each commit.
Then git history shows only code changes.

```bash
pip install nbstripout && nbstripout --install
```

To set up MLflow experiment tracking, see [docs/mlflow-setup.md](docs/mlflow-setup.md).
