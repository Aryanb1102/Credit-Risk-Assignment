# Credit Rating Transition Modeling

Short description: This project analyzes corporate credit ratings and builds models to predict rating transitions (upgrade, downgrade, stable) using financial ratios, then visualizes key diagnostics and model performance.

## Instructions

1. Create and activate a virtual environment

```powershell
cd "d:\Credit Risk"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install pandas scikit-learn matplotlib seaborn openpyxl jupyter ipykernel
```

3. Launch Jupyter and run the notebook

```powershell
jupyter notebook
```

Open the notebook and run all cells.

## Figures

1. Rating and Transition Overview

![Rating and Transition Overview](<Rating and Tranistion Overview.png>)

2. Empirical One-Year Rating Transition Matrix

![Empirical One-Year Rating Transition Matrix](<Emperical 1 year Rating Transition Matrix.png>)

3. Transition Direction by Starting Rating Grade

![Transition Direction by Starting Rating Grade](<Transition Direction by Starting Rating Grade.png>)

4. Key Financial Ratios by Transition Direction

![Key Financial Ratios by Transition Direction](<Key Financial Ratios by Transition Direction.png>)

5. Correlations Heatmap: Financial Ratio Predictors

![Correlations Heatmap: Financial Ratio Predictors](<Correlations Heatmap- Financial Ratio Predictors.png>)

6. Confusion Matrices: Rating Transition Prediction

![Confusion Matrices: Rating Transition Prediction](<Confusion Matrics- Rating Transition Prediction.png>)

7. Random Forest: Top 20 Importance Features

![Random Forest: Top 20 Importance Features](<Random Forest - top 20 Importance Features.png>)

8. P(Transition | Current Rating): Model Estimates

![P(Transition | Current Rating): Model Estimates](<P ( Transition-Current Rating) - Model Estimates.png>)

9. Precision / Recall / F1 by Model

![Precision / Recall / F1 by Model](<Precision Recall, F1 by model.png>)
