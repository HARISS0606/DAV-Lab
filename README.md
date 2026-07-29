# CS4503: Data Analytics and Visualization — Lab Manual (Experiments 1–5)

Lab manual notebooks for **CS4503: Data Analytics and Visualization**, Chennai Institute of Technology.

This repository contains **all 5 experiments** from the lab manual:

| # | Experiment | Folder |
|---|------------|--------|
| 1 | Installation and Exploration (NumPy, SciPy, Jupyter, Statsmodels, Pandas, Matplotlib, Seaborn, Plotly, Bokeh) | `Experiment-1_Installation_Exploration/` |
| 2 | Data Handling and Analysis (NumPy arrays, Pandas DataFrames, reading files/Excel/web, Iris descriptive analytics) | `Experiment-2_Data_Handling_Analysis/` |
| 3 | Statistical Analysis Using Diabetes Datasets (Univariate, Bivariate/Regression, Multiple Regression, Comparison) | `Experiment-3_Statistical_Analysis_Diabetes/` |
| 4 | Data Visualization and Hypothesis Testing on UCI Diabetes Dataset (Normal Curves, Z-test, T-test, ANOVA) | `Experiment-4_Data_Visualization_Hypothesis_Testing/` |
| 5 | Model Building and Validation (Linear Models, Logistic Models, Time Series Analysis) | `Experiment-5_Model_Building_Validation/` |

## Setup

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Outputs

**All five notebooks have already been executed**, so opening them on GitHub (or locally) shows
the real output of every cell — printed statistics, tables, and plots (histograms, boxplots,
pairplots, regression plots, confusion matrices, etc.) — exactly like the "OUTPUT" sections in the
original lab manual PDF. You don't need to run anything yourself just to see results; re-run only
if you want to reproduce or modify them.

## Datasets

The original UCI/Pima/Google-Play CSV files referenced in the manual weren't included in the PDF,
so **small sample datasets with matching column names were generated** so every notebook runs
end-to-end and produces real output. They ship inside each experiment folder:

- `Experiment-2_Data_Handling_Analysis/data.csv` — generic sample data for Part B
  (columns: `existing_column, another_column, category_column, numeric_column, column1, column2`)
- `Experiment-2_Data_Handling_Analysis/Google_data.csv` — sample Play-Store-style data for Part C
- `Experiment-2_Data_Handling_Analysis/data.xlsx` — sample Excel data for Part C
- `uci_diabetes.csv` / `pima_diabetes.csv` — used in Experiments 3, 4, and 5
  (columns: `Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome`).
  The same two files are copied into each of those experiment folders so each one is self-contained.
- `Experiment-5_Model_Building_Validation/diabetes9.csv` — a synthetic 400-point Glucose **time
  series** (with a gentle upward trend + a repeating 30-step seasonal pattern) used for Experiment 5
  Part C, since time-series decomposition/ARIMA needs many sequential readings rather than the
  ~100-row snapshot datasets used elsewhere.

**If you have the real UCI Diabetes / Pima Indians Diabetes / Google Play Store datasets**, just
replace these files (same filenames, same column names) and re-run the notebooks — everything will
work unchanged, and the numbers/plots will reflect the real data instead of the sample data.

Experiment 2 Part D uses seaborn's built-in Iris dataset loader, so it runs without any external file
and its output reflects the real Iris dataset.

A `datasets/` folder is also included as an optional place to keep larger dataset files locally
(git-ignored by default — see `.gitignore`).

## Structure

```
DAV-Lab/
├── README.md
├── requirements.txt
├── .gitignore
├── datasets/
├── Experiment-1_Installation_Exploration/
│   └── 1_installation_exploration.ipynb
├── Experiment-2_Data_Handling_Analysis/
│   └── 2_data_handling_analysis.ipynb
├── Experiment-3_Statistical_Analysis_Diabetes/
│   ├── 3_statistical_analysis_diabetes.ipynb
│   ├── uci_diabetes.csv
│   └── pima_diabetes.csv
├── Experiment-4_Data_Visualization_Hypothesis_Testing/
│   ├── 4_data_visualization_hypothesis_testing.ipynb
│   ├── uci_diabetes.csv
│   └── pima_diabetes.csv
└── Experiment-5_Model_Building_Validation/
    ├── 5_model_building_validation.ipynb
    ├── uci_diabetes.csv
    ├── pima_diabetes.csv
    └── diabetes9.csv
```

## License

For academic/educational use.
