# Retail Sales Forecasting — Exploratory Data Analysis

An exploratory data analysis of the Rossmann retail store-sales dataset, focused on understanding sales distributions, promotional effects, customer traffic, weekday patterns, and store-level trends as a foundation for future demand forecasting.

> **Scope note:** This repository currently contains the exploratory analysis phase. No forecasting model, accuracy score, or production prediction pipeline is implemented.

---

## Overview

Retail sales vary with day of week, promotions, holidays, store closures, and customer footfall. Understanding these patterns is essential before building a forecasting model, planning store staffing, or allocating inventory.

This project:

- Loads the full Rossmann training data (`train.csv`, 1,017,209 rows).
- Creates a manageable analysis sample from the first 10 stores and exports it as `combined_store_data.csv`.
- Checks missing values and converts the date column.
- Explores sales through distribution, boxplots, a correlation heatmap, and store-level weekly/monthly trend charts.
- Documents descriptive patterns that can inform later forecasting and operational planning work.

The analysis is descriptive. It does not establish causal effects and does not evaluate forecast accuracy.

---

## Key Features

- Loads the 1,017,209-row Rossmann store-sales training file with pandas.
- Samples 942 rows from each of the first 10 stores using a fixed random seed (`random_state=42`).
- Exports the combined sample to `combined_store_data.csv` with 9,420 rows.
- Performs date conversion and missing-value checks.
- Produces six visualizations:
  - Sales distribution histogram
  - Sales by day of week (boxplot)
  - Sales by promotion status (boxplot)
  - Sales–customers correlation heatmap
  - Weekly average sales trend for Store 2
  - Monthly average sales trend for Store 2
- Includes the original Rossmann `train.csv`, `test.csv`, `store.csv`, and `sample_submission.csv` files; only `train.csv` and the derived `combined_store_data.csv` are used by the notebook.

---

## Technology Stack

| Category | Used in this repository |
|---|---|
| Language | Python 3.12.6 (recorded in notebook metadata) |
| Analysis | pandas |
| Visualization | seaborn, matplotlib |
| Environment | Jupyter Notebook with `ipykernel` |
| Data format | CSV |
| Version control | Git / GitHub |

**Not used:** No machine-learning, deep-learning, or time-series forecasting libraries (for example scikit-learn, statsmodels, Prophet, XGBoost) are imported in the notebook. No database is used.

---

## Project Architecture / Workflow

```mermaid
flowchart TD
    A["rossmann-store-sales/train.csv<br/>1,017,209 rows x 9 columns"] --> B["Load with pandas<br/>ISO-8859-1 encoding"]
    B --> C["Select first 10 store IDs"]
    C --> D["Sample 942 rows per store<br/>random_state = 42"]
    D --> E["combined_store_data.csv<br/>9,420 rows x 9 columns"]
    E --> F["Parse Date<br/>Check null values"]
    F --> G["Exploratory analysis"]
    G --> H["Sales distribution<br/>histogram"]
    G --> I["Sales by DayOfWeek<br/>boxplot"]
    G --> J["Sales by Promo<br/>boxplot"]
    G --> K["Sales-Customers<br/>correlation heatmap"]
    E -.-> L["Weekly and monthly average sales<br/>for Store 2 - saved outputs"]
```

The dashed trend branch represents chart outputs preserved in the notebook. The code that defines `df_store` and `store_id` is not present in the committed notebook, so the trend cells are not currently reproducible from a clean run.

---

## Data Analysis / Methodology

### Data Sources and Dataset Characteristics

The notebook uses the Rossmann Store Sales dataset shipped in the repository.

| File | Rows | Columns | Notes |
|---|---:|---:|---|
| `train.csv` | 1,017,209 | 9 | Store-level daily sales, customers, promotion, holiday, and open/closed flags |
| `rossmann-store-sales/train.csv` | 1,017,209 | 9 | Identical copy of `train.csv` (same MD5 checksum) |
| `combined_store_data.csv` | 9,420 | 9 | Derived sample: 942 rows from each of 10 stores |
| `rossmann-store-sales/store.csv` | 1,115 | 10 | Store metadata; present but not analyzed by the notebook |
| `rossmann-store-sales/test.csv` | 41,088 | 7 | Provided for the original competition; not used by the notebook |
| `rossmann-store-sales/sample_submission.csv` | 41,088 | 2 | Provided submission template; not generated or evaluated |

Verified characteristics of `train.csv`:

- 1,115 unique stores.
- Date range: **2013-01-01 to 2015-07-31**.
- 388,080 rows with `Promo = 1`.
- 172,817 rows with `Open = 0`.
- 9 columns: `Store`, `DayOfWeek`, `Date`, `Sales`, `Customers`, `Open`, `Promo`, `StateHoliday`, `SchoolHoliday`.

Verified characteristics of `combined_store_data.csv`:

- 10 stores (`Store` 1–10).
- 9,420 rows (942 per store).
- Date range: **2013-01-01 to 2015-07-31**.
- 1,600 rows with `Open = 0`.
- No missing values reported by `df.isnull().sum()`.

### Data Preprocessing and Cleaning

1. Load `train.csv` with `encoding='ISO-8859-1'`.
2. Select the first 10 unique store IDs.
3. Randomly sample 942 rows per store with `random_state=42`.
4. Concatenate the samples and write `combined_store_data.csv`.
5. Reload the combined file and convert `Date` to a pandas datetime type.
6. Check null counts across all nine columns.

No outlier removal, imputation, duplication checks, feature engineering, normalization, or train/test split is performed.

### Exploratory Analysis

- **Sales distribution:** A histogram (`bins=50`) exposes the shape of daily sales, including a zero-sales spike caused by closed stores.
- **Day-of-week analysis:** A boxplot compares sales distributions across `DayOfWeek` values 1–7.
- **Promotion analysis:** A boxplot compares sales with and without promotions.
- **Correlation analysis:** A heatmap of `Sales` and `Customers`, annotated with the correlation coefficient.
- **Store trend analysis:** Weekly and monthly mean sales are plotted for Store 2 using saved notebook outputs.

### Statistical Methods

Only descriptive statistics and a Pearson correlation between `Sales` and `Customers` are used. No hypothesis tests, confidence intervals, regression, time-series decomposition, stationarity testing, or predictive modeling is implemented.

---

## Key Results and Insights

The following values were computed from `combined_store_data.csv`; the correlation is also shown in the saved heatmap output.

| Metric | Result |
|---|---:|
| Sampled rows | 9,420 |
| Stores represented | 10 |
| Zero-sales rows | 1,600 (17.0%) |
| All zero-sales rows have `Open = 0` | Yes |
| Mean sales, all rows | 5,229.0 |
| Median sales, all rows | 5,291.5 |
| Mean sales, open store-days only | 6,298.8 |
| Median sales, open store-days only | 5,819.0 |
| Sales–Customers correlation | 0.96 (chart annotation; recomputed 0.955) |
| Mean sales with promo, open days | 7,529.2 |
| Mean sales without promo, open days | 5,291.6 |
| Highest open-day mean by `DayOfWeek` | `DayOfWeek = 1`: 7,559.9 |
| Lowest open-day mean by `DayOfWeek` | `DayOfWeek = 6`: 4,808.1 |
| `DayOfWeek = 7` open records in sample | 0 of 1,340 |

**Interpretation supported by the data:**

- Store closures explain every zero-sales record in the sample.
- Sales and customer counts are strongly positively associated in this sample.
- Promotional days have higher mean sales among open store-days, but this is an unadjusted association and should not be read as a causal effect.
- Sales differ substantially by day of week; the sample contains no open records for `DayOfWeek = 7`.

The saved weekly and monthly charts for Store 2 show substantial short-term variation and recurring peaks. They are visual outputs only; no forecast values, confidence intervals, or error metrics are produced.

---

## Project Structure

```text
sales_forecasting/
├── README.md
├── Untitled.ipynb                  # Main EDA notebook
├── train.csv                       # Rossmann training data (root copy)
├── combined_store_data.csv         # Derived 10-store sample
├── rossmann-store-sales/
│   ├── train.csv                   # Identical copy of root train.csv
│   ├── test.csv                    # Competition test features (unused)
│   ├── store.csv                   # Store metadata (unused)
│   └── sample_submission.csv       # Submission template (unused)
├── assets/
│   ├── sales_distribution.png
│   ├── sales_by_dayofweek.png
│   ├── sales_by_promo.png
│   ├── correlation_matrix.png
│   ├── weekly_avg_sales.png
│   └── monthly_avg_sales.png
└── .ipynb_checkpoints/
    └── Untitled-checkpoint.ipynb   # Older notebook checkpoint
```

---

## Installation and Setup

There is no `requirements.txt` or environment lock file in the repository. Install the libraries imported by the notebook:

```bash
git clone https://github.com/kmashfaque/sales_forecasting.git
cd sales_forecasting

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install pandas seaborn matplotlib jupyter
```

The notebook metadata records Python **3.12.6**; other Python versions were not documented as tested.

---

## How to Run

Launch Jupyter from the repository root:

```bash
jupyter notebook Untitled.ipynb
```

Then:

1. Run the import cell.
2. Run the data-loading and sampling cell to use `train.csv`, or skip sampling and load the existing `combined_store_data.csv`.
3. Run the date-conversion, null-check, and EDA cells through the correlation heatmap.
4. Use the saved outputs for the weekly/monthly Store 2 trends.

**Reproducibility note:** The current notebook is not fully runnable end-to-end. The weekly/monthly trend cells reference `df_store` and `store_id`, which are not defined in the committed source, and later cells reference a Superstore-style `Order Date` column that is not present in the current Rossmann dataset. Running those cells will fail. The charts they produced remain stored in the notebook outputs.

Minimal plotting example using the committed sample:

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv("combined_store_data.csv", parse_dates=["Date"])

sns.histplot(df["Sales"], bins=50)
plt.title("Sales Distribution")
plt.show()

sns.boxplot(x="DayOfWeek", y="Sales", data=df)
plt.title("Sales by Day of Week")
plt.show()
```

---

## Screenshots / Visualizations

All images below were extracted from the saved output cells of `Untitled.ipynb`; they are not simulated or recreated.

| Sales distribution | Sales by day of week |
|---|---|
| ![Sales distribution](assets/sales_distribution.png) | ![Sales by day of week](assets/sales_by_dayofweek.png) |

| Sales by promotion status | Sales–customers correlation |
|---|---|
| ![Sales by promotion](assets/sales_by_promo.png) | ![Correlation matrix](assets/correlation_matrix.png) |

| Weekly average sales, Store 2 | Monthly average sales, Store 2 |
|---|---|
| ![Weekly average sales](assets/weekly_avg_sales.png) | ![Monthly average sales](assets/monthly_avg_sales.png) |

---

## Limitations and Future Improvements

### Implemented limitations

- No forecasting model, prediction output, validation split, or accuracy metric exists despite the repository name.
- The analysis sample covers only the first 10 of 1,115 stores and uses random sampling rather than a time-based or stratified design.
- `store.csv`, `test.csv`, and `sample_submission.csv` are present but unused.
- The notebook is not reproducible end-to-end because of undefined `df_store`/`store_id` variables and stale cells referencing a different dataset schema.
- The `StateHoliday` column triggers a mixed-dtype warning when loaded without an explicit dtype.
- No requirements file, test suite, or CI workflow is provided.
- The analysis is descriptive; it does not control for store, assortment, competition, or holiday effects.

### Proposed improvements (not implemented)

- Refactor the notebook into a linear, reproducible analysis pipeline.
- Define store subsets explicitly and document the sampling rationale.
- Join `store.csv` metadata to examine store type, assortment, competition distance, and Promo2.
- Add time-series features such as lags, rolling means, month, and holiday indicators.
- Establish a forecast baseline and evaluate it with a time-based train/validation split and documented error metrics.
- Export analysis-ready tables and publication-quality figures.
- Add `requirements.txt`, tests, and reproducible notebook execution.

---

## Author

**K. M. Ashfaque Rahaman**

GitHub: [kmashfaque](https://github.com/kmashfaque)
