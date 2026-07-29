# CS4503: Data Analytics and Visualization — Lab Manual (Experiments 1–3)

Lab manual notebooks for **CS4503: Data Analytics and Visualization**, Chennai Institute of Technology.

This repository currently contains **Experiments 1 to 3**:

| # | Experiment | Folder |
|---|------------|--------|
| 1 | Installation and Exploration (NumPy, SciPy, Jupyter, Statsmodels, Pandas, Matplotlib, Seaborn, Plotly, Bokeh) | `Experiment-1_Installation_Exploration/` |
| 2 | Data Handling and Analysis (NumPy arrays, Pandas DataFrames, reading files/Excel/web, Iris descriptive analytics) | `Experiment-2_Data_Handling_Analysis/` |
| 3 | Statistical Analysis Using Diabetes Datasets (Univariate, Bivariate/Regression, Multiple Regression, Comparison) | `Experiment-3_Statistical_Analysis_Diabetes/` |

## Setup

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Outputs

**All three notebooks have already been executed**, so opening them on GitHub (or locally) shows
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
- `Experiment-3_Statistical_Analysis_Diabetes/uci_diabetes.csv`
- `Experiment-3_Statistical_Analysis_Diabetes/pima_diabetes.csv`
  (both with columns: `Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome`)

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
└── Experiment-3_Statistical_Analysis_Diabetes/
    └── 3_statistical_analysis_diabetes.ipynb
```

## License

For academic/educational use.
