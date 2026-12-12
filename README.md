![Heart Disease Study · Streamlit · scikit-learn · XGBoost](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#check-the-experiment"><strong>Evaluation</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# Heart disease classification study

Compare six fitted classifiers using one feature form. [app.py](app.py) encodes the selected inputs and presents the output of a single estimator at a time.

> [!IMPORTANT]
> For learning with example data only. This project does not establish clinical accuracy. Do not enter identifiable patient data or use the output for care decisions.

## How the form becomes a row

The same eleven positions feed each classifier. The [preprocessing function](app.py) looks up category positions in the sidebar option lists, so changing the order of those lists changes the numeric input.

| Positions | Values in order |
| --- | --- |
| 1–3 | Age, sex, chest pain |
| 4–6 | Resting blood pressure, cholesterol, fasting blood sugar |
| 7–9 | Resting ECG, maximum heart rate, exercise angina |
| 10–11 | Oldpeak, ST slope |

For a reproducible comparison, record the selected options and the estimator filename together. Change only the estimator on the second run.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt streamlit
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

The requirements file lists the estimators’ dependencies. The command adds Streamlit for the form.

Use a synthetic example and complete every sidebar control before selecting an estimator. The option lookups depend on each categorical value being set. Switch models while keeping the inputs unchanged. The six paths share one ordered feature row.

| Sidebar option | Saved estimator |
| --- | --- |
| Random Forest | `random_forest_model.joblib` |
| SVM | `SVM_model.joblib` |
| XG Boost | `XGB_model.joblib` |
| Logistic | `logistic_Regression_model.joblib` |
| Decision | `Decision_Tree_model.joblib` |
| KNeighbors | `KNeighbors_model.joblib` |

## Check the experiment

![11 features → One estimator → Class label](docs/assets/readme/workflow.svg)

Review the encodings and any scaling in [Main.ipynb](Main.ipynb) against the form before comparing results. Keep the six trusted Joblib files in the root directory. The displayed class is not a calibrated probability. The [CSV](heart.csv) is training material and is unnecessary for a single app prediction.

Created by [Tanuj Jain](https://github.com/TANUJ0751).
