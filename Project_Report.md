# Machine Learning Mini Project Portfolio Report



**Assignment:** Training Central beginner machine learning project assignment  
**GitHub repository:** https://github.com/balazii/ai-ml-mini-project-portfolio

## 1. Introduction

This portfolio implements all 15 project options listed in the assignment across regression, classification, and clustering. The assignment checklist says one project from each category can be sufficient when all three types are required; this expanded version covers every listed option.

The goal is to practice data collection, data quality checks, exploratory analysis, visualisation, model implementation, model comparison, interpretation, and conclusions using public educational datasets.

## 2. Problem Statement

The portfolio contains five continuous-value prediction tasks, five classification tasks, and five clustering tasks. Each project has a separate problem statement and dataset description in the notebook. The clustering models never receive the known class/reference labels as input; any available labels are used only for post-hoc comparison.

## 3. Dataset Description

The projects use public datasets from scikit-learn, the UCI Machine Learning Repository, and public GitHub mirrors of datasets linked from the assignment.

### 1. 1. Regression - California Housing Price Prediction

- **Problem:** Estimate California census-block median home values from demographic and geographic features. The target is a block-level median in units of $100,000, not an individual appraisal.
- **Dataset:** [source and description](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Ridge Regression, Decision Tree, Random Forest
- **Evaluation:** MAE, RMSE, and R-squared on a held-out test set.

### 2. 2. Regression - Student Performance Prediction

- **Problem:** Predict final Math grade G3 from school, family, study, and earlier grade information. G1 and G2 are prior-period grades and are retained as available predictors.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/320/student+performance)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Ridge Regression, Decision Tree, Random Forest
- **Evaluation:** MAE, RMSE, and R-squared on a held-out test set.

### 3. 3. Regression - Medical Insurance Cost Prediction

- **Problem:** Predict individual insurance charges from age, BMI, children, smoking status, region, and sex. Numeric and categorical features are imputed and encoded inside each training pipeline.
- **Dataset:** [source and description](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Ridge Regression, Decision Tree, Random Forest
- **Evaluation:** MAE, RMSE, and R-squared on a held-out test set.

### 4. 4. Regression - Used Car Price Prediction

- **Problem:** Estimate a used car's selling price from year, kilometers driven, fuel, seller type, transmission, ownership, and manufacturer. The model uses the manufacturer's first word as a compact brand feature.
- **Dataset:** [source and description](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Ridge Regression, Decision Tree, Random Forest
- **Evaluation:** MAE, RMSE, and R-squared on a held-out test set.

### 5. 5. Regression - Bike Rental Demand Prediction

- **Problem:** Predict hourly rental demand from calendar, season, weather, and temperature features. The row ID, date text, and casual/registered counts are excluded because they identify rows or directly add up to the target.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Ridge Regression, Decision Tree, Random Forest
- **Evaluation:** MAE, RMSE, and R-squared on a held-out test set.

### 6. 6. Classification - Iris Flower Classification

- **Problem:** Classify Iris flowers as setosa, versicolor, or virginica from four sepal and petal measurements.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/53/iris)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Logistic Regression, Decision Tree, Random Forest
- **Evaluation:** Accuracy, balanced accuracy, macro precision, macro recall, macro F1, and a confusion matrix.

### 7. 7. Classification - Heart Disease Prediction

- **Problem:** Classify presence or absence of heart disease in the processed Cleveland sample. The original outcome is converted to binary (0 versus greater than 0); '?' feature values are imputed in the training pipeline.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Logistic Regression, Decision Tree, Random Forest
- **Evaluation:** Accuracy, balanced accuracy, macro precision, macro recall, macro F1, and a confusion matrix.

### 8. 8. Classification - Spam Email Detection

- **Problem:** Identify spam (1) versus non-spam (0) using 57 word-frequency, character-frequency, and capital-run features in the UCI Spambase dataset.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/94/spambase)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Logistic Regression, Decision Tree, Random Forest
- **Evaluation:** Accuracy, balanced accuracy, macro precision, macro recall, macro F1, and a confusion matrix.

### 9. 9. Classification - Bank Marketing Subscription Prediction

- **Problem:** Predict whether a customer subscribed to a term deposit. The call duration column is excluded because it is known only after the campaign contact and would leak information into a pre-call prediction.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Logistic Regression, Decision Tree, Random Forest
- **Evaluation:** Accuracy, balanced accuracy, macro precision, macro recall, macro F1, and a confusion matrix.

### 10. 10. Classification - Wine Quality

- **Problem:** Classify red wine as quality score 6 or higher versus 5 or lower using its measured chemical properties. The original quality score is removed after creating the binary target to prevent leakage.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/186/wine+quality)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** Logistic Regression, Decision Tree, Random Forest
- **Evaluation:** Accuracy, balanced accuracy, macro precision, macro recall, macro F1, and a confusion matrix.

### 11. 11. Clustering - Mall Customer Segmentation

- **Problem:** Discover groups in customer age, gender, annual income, and spending score. CustomerID is retained only as an identifier and excluded from clustering.
- **Dataset:** [source and description](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** K-Means, Agglomerative Clustering, DBSCAN
- **Evaluation:** Silhouette score, cluster profiles, PCA visualisation, and post-hoc ARI where reference labels are available.

### 12. 12. Clustering - Wholesale Customer Segmentation

- **Problem:** Group wholesale buyers using annual spending across six product categories. Channel and region are held aside from clustering and Channel is used only for post-hoc ARI comparison. Spending features are log-transformed to reduce skew.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/292/wholesale+customers)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** K-Means, Agglomerative Clustering, DBSCAN
- **Evaluation:** Silhouette score, cluster profiles, PCA visualisation, and post-hoc ARI where reference labels are available.

### 13. 13. Clustering - Online Retail Customer Segmentation

- **Problem:** Create Recency, Frequency, and Monetary (RFM) customer features from the UCI transaction workbook. Rows without customer IDs, cancellations, non-positive quantities/prices, duplicates, and invalid dates are removed before aggregation. No class labels are used.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** K-Means, Agglomerative Clustering, DBSCAN
- **Evaluation:** Silhouette score, cluster profiles, PCA visualisation, and post-hoc ARI where reference labels are available.

### 14. 14. Clustering - Student Performance

- **Problem:** Discover student profiles using demographic, family, school, and study information. Grade columns G1, G2, and G3 are excluded from model inputs; an achievement band derived from G3 is used only after clustering for post-hoc ARI.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/320/student+performance)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** K-Means, Agglomerative Clustering, DBSCAN
- **Evaluation:** Silhouette score, cluster profiles, PCA visualisation, and post-hoc ARI where reference labels are available.

### 15. 15. Clustering - Wheat Seeds

- **Problem:** Group wheat kernels by seven physical measurements. The known variety label is held out of every clustering fit and used only for post-hoc ARI comparison.
- **Dataset:** [source and description](https://archive.ics.uci.edu/dataset/236/seeds)
- **Preprocessing:** duplicates and missing values are inspected; numeric fields are imputed/scaled and categorical fields are encoded in the training pipeline. Project-specific leakage controls are documented in the notebook.
- **Models:** K-Means, Agglomerative Clustering, DBSCAN
- **Evaluation:** Silhouette score, cluster profiles, PCA visualisation, and post-hoc ARI where reference labels are available.


## 4. Data Preprocessing

The notebook checks dataset shape, duplicate rows, missing values, summary statistics, and target distributions before modeling. It removes duplicate records and missing targets. Numeric features are median-imputed and standardized; categorical features are mode-imputed and one-hot encoded inside each supervised training pipeline to prevent information from the test set leaking into preprocessing.

Project-specific steps include:

- Bike demand: exclude row ID, date text, and casual/registered counts, which sum to total demand.
- Heart disease: convert the original outcome to a binary disease indicator and impute '?' feature values in the training pipeline.
- Bank marketing: exclude call duration because it is only known after contacting the customer.
- Wine quality: convert the numeric quality score to a binary target, then remove the original score from predictors.
- Used cars: derive a compact manufacturer feature from the car name.
- Online Retail: remove duplicates, missing customer IDs, cancellations, non-positive quantities/prices, and invalid dates before building customer-level RFM features.
- Wholesale, student profiles, and seeds: keep available class/reference labels out of clustering inputs.

## 5. Exploratory Data Analysis and Visualisation

Every project produces a preview and descriptive statistics, a target or feature distribution plot, and a correlation heatmap for numeric features where available. Supervised projects also show an actual-versus-predicted plot or confusion matrix. Clustering projects show cluster profiles and a PCA projection of K-Means groups.

## 6. Model Implementation

### Regression

Ridge Regression, Decision Tree, and Random Forest are trained and compared for each regression dataset.

### Classification

Logistic Regression, Decision Tree, and Random Forest are trained and compared for each classification dataset. The split is stratified when the class counts allow it.

### Clustering

K-Means, Agglomerative Clustering, and DBSCAN are fit on prepared features. For Seeds, Wholesale Customers, and Student Performance, available reference labels are held aside and used for ARI only after fitting. Mall Customers and Online Retail have no reference cluster labels in this workflow.

## 7. Results

Run the notebook from top to bottom to generate actual comparison tables for all 15 projects. Regression tables report MAE, RMSE, and R-squared; classification tables report accuracy, balanced accuracy, macro precision, macro recall, and macro F1; clustering tables report silhouette score, cluster count, noise count, and post-hoc ARI where applicable.

No numerical results are guessed or pre-filled. The notebook prints each project's measured scores and consolidated results after execution. Compare models within the same project because metrics from different datasets are not directly comparable.

## 8. Conclusion

The full set of assignment options is implemented in one reproducible notebook. The project-specific tables, plots, and cluster summaries provide the evidence needed to discuss which models perform best, where predictions fail, which clusters are useful, and what limitations apply. The datasets are instructional samples; they should not be treated as current clinical, financial, or individual-level decision systems.

## 9. GitHub Repository

The anonymized, public project files are available at:

https://github.com/balazii/ai-ml-mini-project-portfolio
