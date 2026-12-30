# Supply Chain Forecasting Dashboard

> A practical monthly raw material demand forecasting workspace built around a single, reproducible Jupyter notebook.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/Forecast%20horizon-12%20months-16A085" alt="12 month forecast horizon">
  <img src="https://img.shields.io/badge/Models-13-6C5CE7" alt="13 forecasting models">
  <img src="https://img.shields.io/badge/Notebook-ts1.ipynb-F37626?logo=jupyter&logoColor=white" alt="Jupyter notebook">
</p>

This project evaluates 13 forecasting approaches against monthly raw-material demand. It keeps the workflow easy to inspect: load the history, train on data through December 2023, forecast January–December 2024, compare errors, and visualize the results.

## Project flow

```mermaid
flowchart LR
    A[Monthly demand CSV] --> B[Prepare dates and features]
    B --> C[Train through Dec 2023]
    C --> D[Generate 2024 forecasts]
    D --> E[Calculate MAD, MAPE, WAPE, accuracy, bias, tracking signal]
    E --> F[Rank models by WAPE]
    F --> G[Interactive Plotly charts]
```

## Forecasting methods

| Family | Methods |
| --- | --- |
| Baselines | Naive, Moving Average, Weighted Moving Average |
| Smoothing | Exponential Smoothing, Seasonal Index, Croston, Holt, Holt-Winters |
| Statistical | ARIMA, SARIMA |
| Machine learning | Linear Regression, Lag-based Random Forest, XGBoost |

The notebook uses recursive forecasting for the lag-based models: once a future value is predicted, it becomes the lag input for the next month. Actual 2024 demand is reserved for evaluation and is not used to generate later test forecasts.

## Repository layout

```text
├── ts1.ipynb                                      # Main forecasting notebook
├── monthly_demand.csv                             # Monthly demand input
├── Monthly_Raw_Material_Demand_17_Years_*.xlsx    # Source workbook
├── requirements.txt                               # Python dependencies
└── .vscode/                                       # Workspace interpreter settings
```

## Quick start

### 1. Create and activate an environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 3. Run the notebook

Open `ts1.ipynb` in VS Code or Jupyter, select the project `.venv` kernel, and choose **Run All**.

The notebook produces:

- One consolidated model-ranking table sorted by WAPE.
- A 2024 actual-versus-forecast chart.
- A Linear Regression fit and future-prediction chart.
- A WAPE comparison chart.
- An Exponential Smoothing alpha-versus-training-MAD chart.

## Metrics

- **MAD:** mean absolute deviation.
- **MAPE:** mean absolute percentage error.
- **WAPE:** total absolute error divided by total actual demand.
- **Forecast Accuracy:** `1 - WAPE`.
- **Bias:** signed total error divided by total actual demand.
- **Tracking Signal:** cumulative error divided by MAD.

Lower WAPE is better. Tied WAPE values receive the same rank.

## Data split

| Purpose | Period |
| --- | --- |
| Training | January 2008 – December 2023 |
| Evaluation | January 2024 – December 2024 |

The workbook is retained as the original source reference; the notebook reads the lightweight CSV for its normal run.

## Notes

The project intentionally keeps model implementations visible in `ts1.ipynb`, making it suitable for learning, review, and experimentation. To add a new model, place it in the forecast-generation section, register its forecast column in the shared method dictionary, and include it in the common evaluation table.

## License

No license has been specified yet. Add one before distributing the project publicly.
