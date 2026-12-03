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
| [student_performance.ipynb](student_performance.ipynb) | Exploratory analysis, Spearman and OLS, comparison of four regression models, feature ablation, and test evaluation |
| [student_performance_synthetic.ipynb](student_performance_synthetic.ipynb) | Compares original training data with original training data augmented by an equal number of synthetic rows |
| [data/raw](data/raw) | Original Mathematics and Portuguese CSVs and their accompanying dataset notes |
| [data/synthetic](data/synthetic) | Regenerable synthetic training CSVs, one for each subject |
| [requirements.txt](requirements.txt) | Python dependencies pinned to the versions used in the notebooks |

## Run locally

Use Python 3.14 and a notebook editor such as VS Code with Jupyter support. From the repository root, create an environment and install the dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Select the `.venv` kernel in your editor. Run each notebook from the repository root using **Run All**. The synthetic notebook regenerates the two CSVs in `data/synthetic/`.

## Experiment

The notebooks use the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance). Mathematics (395 rows) and Portuguese (649 rows) are modeled separately. The target is the final grade `G3`, and the five predictors are `studytime`, `absences`, `failures`, `schoolsup`, and `famsup`.

The main experiment compares Linear Regression, Random Forest, XGBoost, and SVR. It uses an 80/20 split with seed `2026` and selects hyperparameters with five-fold cross-validation on the training data. The augmentation experiment uses the same parameters and original test rows.

| Subject | Lowest test RMSE | Model |
| --- | ---: | --- |
| Mathematics | 3.900 | XGBoost |
| Portuguese | 2.802 | Random Forest |

The paired tests found insufficient evidence of model differences after Holm correction. In the exploratory augmentation experiment, RMSE fell in three of eight model–subject comparisons. Training on original data produced the lowest observed RMSE in each subject.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

NumPy, pandas, SciPy, statsmodels, XGBoost, and Matplotlib support the analysis.

## License

See [LICENSE](LICENSE) for the project's MIT license.
