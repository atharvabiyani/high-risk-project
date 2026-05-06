# AI-Enhanced Fetal Health Assessment from Cardiotocography

This project explores machine learning for fetal health classification using cardiotocography (CTG) exam data. The goal is to distinguish normal, suspect, and pathological fetal health states while making model behavior interpretable enough for clinical decision-support discussion.

The main notebook builds an end-to-end pipeline using the UCI Cardiotocography dataset, class-imbalance handling, multiple supervised learning models, a soft-voting ensemble, and SHAP-based explainability.

## Project Contents

- `fetal_health_xai.ipynb` - main analysis notebook with data loading, preprocessing, modeling, evaluation, SHAP explanations, and clinical decision-support prototype logic.
- `report.pdf` / `report.docx` - written project report.
- `slides.pdf` - presentation slides.
- `figures/` - generated figures used in the notebook, report, and slides.
- `model_results.csv` - saved model performance summary.

## Dataset

The project uses the UCI Machine Learning Repository Cardiotocography dataset:

- 2,126 fetal CTG records
- 21 numeric CTG-derived features
- 3 fetal health classes: normal, suspect, and pathological
- Labels based on expert obstetrician assessment

If the raw dataset is included locally, the notebook expects it at:

```text
dataset_raw/CTG.xls
```

The dataset is publicly available from the UCI Machine Learning Repository: [Cardiotocography Dataset](https://archive.ics.uci.edu/dataset/193/cardiotocography).

## Methods

The notebook follows this workflow:

1. Load and clean the CTG dataset.
2. Select CTG features and fetal health labels.
3. Split the data using a stratified train/test split.
4. Scale features with `StandardScaler`.
5. Address class imbalance with SMOTE on the training set only.
6. Train and compare multiple classifiers:
   - Logistic Regression
   - Random Forest
   - Gradient Boosting
   - XGBoost
   - LightGBM
   - AdaBoost
   - Soft Voting Ensemble
7. Evaluate performance using accuracy, macro F1, weighted F1, ROC-AUC, confusion matrices, and cross-validation.
8. Use SHAP to explain global feature importance and individual predictions.

## Key Results

The strongest models reached about 94.8% test accuracy. Gradient Boosting achieved the highest macro F1 score, while the soft-voting ensemble produced the highest weighted AUC.

Selected results from `model_results.csv`:

- Gradient Boosting: 94.84% accuracy, 0.901 macro F1, 0.982 weighted AUC
- Soft Voting Ensemble: 94.84% accuracy, 0.897 macro F1, 0.987 weighted AUC
- XGBoost: 94.60% accuracy, 0.890 macro F1, 0.986 weighted AUC
- Random Forest: 94.37% accuracy, 0.894 macro F1, 0.986 weighted AUC

## Figures

The `figures/` folder contains visual outputs including:

- Class distribution and SMOTE effect
- Feature distributions and correlation heatmap
- Model comparison plots
- Confusion matrices
- ROC and precision-recall curves
- SHAP global, class-level, individual, interaction, and dependence plots
- Methodology workflow diagram

## Running the Notebook

Create a Python environment and install the main dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm shap openpyxl
```

Then open and run:

```text
fetal_health_xai.ipynb
```

Optional dependencies for regenerating the report or slides:

```bash
pip install fpdf2 python-docx python-pptx
```

## Reproducing Artifacts

If the helper scripts are included in the repository, they can regenerate project artifacts:

```bash
python generate_workflow_figure.py
python generate_report.py
python generate_report_docx.py
python generate_slides.py
```

These scripts expect the generated figures to be available in `figures/`.

## Important Note

This project is for academic and exploratory use only. It is not a validated medical device and should not be used for clinical diagnosis or treatment decisions.
