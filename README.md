<div align="center">
  <h1>Student Performance Prediction</h1>
  <p><strong>Predicting final grades from attendance, study habits, and educational support</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square" alt="Python 3.14">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License">
  </p>
  <p>A notebook-based regression study of final grades in Mathematics and Portuguese.</p>
</div>

## Project files

| Path | Purpose |
| --- | --- |
| [student_performance.ipynb](student_performance.ipynb) | Experiment flow, exploratory analysis, comparison of four regression models, feature ablation, and synthetic data augmentation |
| [data/raw](data/raw) | Original Mathematics and Portuguese CSVs and their accompanying dataset notes |
| [data/synthetic](data/synthetic) | Synthetic training rows generated from the original training splits |
| [requirements.txt](requirements.txt) | Python dependencies pinned to the versions used in the notebook |

## Run locally

Use Python 3.14 and a notebook editor such as VS Code with Jupyter support. From the repository root, create an environment and install the dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Select the `.venv` kernel in your editor. Run [student_performance.ipynb](student_performance.ipynb) from the repository root using **Run All**.

## Experiment

The notebook uses the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance). Mathematics (395 rows) and Portuguese (649 rows) are modeled separately. The target is the final grade `G3`, and the five predictors are `studytime`, `absences`, `failures`, `schoolsup`, and `famsup`.

The experiment compares Linear Regression, Random Forest, Extra Trees, and Ridge. It uses an 80/20 split with seed `2026` and selects hyperparameters with five-fold cross-validation on the training data.

| Subject | Lowest test RMSE | Model |
| --- | ---: | --- |
| Mathematics | 4.139 | Random Forest |
| Portuguese | 2.795 | Random Forest |

The paired tests found insufficient evidence of model differences after Holm correction.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

NumPy, pandas, SciPy, statsmodels, and Matplotlib support the analysis.

## License

See [LICENSE](LICENSE) for the project's MIT license.
