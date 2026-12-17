# Machine Learning Mini Project Portfolio

**GitHub repository:** https://github.com/balazii/ai-ml-mini-project-portfolio

This repository contains one beginner-level project from each category in the Training Central assignment:

| Category | Project | Dataset |
| --- | --- | --- |
| Regression | California House Price Prediction | scikit-learn California Housing |
| Classification | Iris Flower Classification | UCI Iris |
| Clustering | Wheat Seeds Clustering | UCI Seeds |

The notebook covers dataset understanding, cleaning, EDA, visualisation, model implementation, evaluation, comparison, and conclusions. It compares three regressors, four classifiers, and three clustering approaches. For clustering, variety labels are withheld during fitting and used only in post-hoc comparison.

## Run

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook ML_Mini_Project_Portfolio.ipynb
```

Run all notebook cells from top to bottom. First execution downloads datasets from their listed sources. Save the executed notebook so its comparison tables and visualisations are included in the submission.

## Data sources

- California Housing: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html
- Iris: https://archive.ics.uci.edu/dataset/53/iris
- Seeds: https://archive.ics.uci.edu/dataset/236/seeds

## Deliverables

- `ML_Mini_Project_Portfolio.ipynb` â€” complete implementation and calculated outputs after execution.
- `Project_Report.md` â€” structured project report aligned with the assignment.
- `requirements.txt` â€” Python dependencies.

Metrics are intentionally computed from the real datasets when the notebook runs; no unexecuted or estimated scores are presented as experimental results.

