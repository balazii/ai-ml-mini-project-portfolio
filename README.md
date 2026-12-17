# Machine Learning Mini Project Portfolio - All 15 Projects

This repository contains a Jupyter notebook and structured report implementing all 15 beginner project options from the Training Central assignment: five regression, five classification, and five clustering projects.

The assignment checklist says one project per category can be sufficient if the task requires all three machine learning types. This portfolio includes all listed options as requested.

## Projects

- Regression: California Housing, Student Performance, Medical Insurance Costs, Used Car Prices, Bike Rental Demand.
- Classification: Iris, Heart Disease, Spam Detection, Bank Marketing, Wine Quality.
- Clustering: Mall Customers, Wholesale Customers, Online Retail RFM, Student Profiles, Wheat Seeds.

## Files

- `ML_Mini_Project_Portfolio.ipynb`: all fifteen end-to-end analyses, preprocessing, plots, three algorithms per task, and score comparisons.
- `Project_Report.md`: structured report covering datasets, preprocessing, analysis, models, results, and conclusions.
- `requirements.txt`: Python dependencies.
- `.gitignore`: ignores notebook checkpoints and Python cache files.

## Run

1. Use Python 3.10 or later.
2. Install dependencies: `python -m pip install -r requirements.txt`
3. Open `ML_Mini_Project_Portfolio.ipynb` in Jupyter.
4. Run all cells from top to bottom. Public dataset downloads require an internet connection.

The notebook prints actual model scores when it runs. It does not contain fabricated output tables.

## Data and metric notes

- Dataset links are shown beside every project in the notebook.
- Preprocessing is fitted inside supervised pipelines after the train/test split.
- The bank campaign model omits post-contact call duration.
- The bike model omits row IDs, date text, and component counts that sum to the target.
- Clustering labels are held out from fitting and used only for post-hoc ARI comparisons.
