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

## Datasets

Experiment 3 expects two CSV files placed alongside the notebook (or update the path in the first
code cell):

- `uci_diabetes.csv`
- `pima_diabetes.csv`

Both should contain the columns:
`Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome`

A `datasets/` folder is included as a place to store these files locally (not tracked by git —
see `.gitignore`).

Experiment 2 Part D uses seaborn's built-in Iris dataset loader, so it runs without any external file.
Experiment 2 Parts B and C reference a generic `data.csv` / `Google_data.csv` / `data.xlsx` — update
the filenames/column names to match whatever dataset you're using.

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
