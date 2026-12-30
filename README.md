# SWYNEX Internship – Task 02
## Build Chronological Baseline for Demand Forecasting

### Project Overview

This project was completed as part of the SWYNEX ML Engineer Internship.

The objective of this task was to build and compare two baseline forecasting models using a fictional demand dataset. The models were evaluated on a chronological holdout dataset to understand how accurately they predict future demand.

### Objectives

- Understand and validate the supplied dataset.
- Split data chronologically into training and holdout sets.
- Build a Last-Value baseline model.
- Build a Moving Average (7) baseline model.
- Evaluate both models using MAE and RMSE.
- Visualize actual demand against predicted demand.
- Perform validation tests and document the results.

### Dataset Information

The supplied practice dataset contains 160 records and four columns:

| Column | Description |
|---|---|
| `date` | Date of the observation |
| `sku` | Synthetic product identifier |
| `units` | Demand in units |
| `promotion` | Promotion indicator (0 or 1) |

The dataset is fictional and used only for learning purposes.

### Methodology

**1. Data Validation**

Checked the dataset for:
- Missing values
- Invalid dates
- Negative unit values
- Invalid promotion values
- Duplicate date-SKU records

**2. Chronological Train-Holdout Split**

The data was divided based on unique dates, without randomly shuffling records.

- Training: 80% (43 dates, 129 rows)
- Holdout: 20% (11 dates, 31 rows)

Training period: 1 January 2026 – 12 February 2026

Holdout period: 13 February 2026 – 23 February 2026

**3. Baseline Models**

- **Last-Value:** Uses the last observed demand value for each SKU in the training period as its prediction.
- **Moving Average (7):** Uses the average of the last seven available training observations for each SKU.

**4. Model Evaluation**

Two evaluation metrics were used:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted demand.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more importance to larger errors.

### Results

| Model | MAE | RMSE |
|---|---:|---:|
| Last-Value | 4.710 | 5.809 |
| Moving Average (7) | 4.221 | 4.996 |

The Moving Average (7) baseline performed better overall because it achieved lower MAE and RMSE on the chronological holdout.

However, performance varied slightly across individual SKUs.

### Validation Results

Three validation cases were performed:

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Missing or empty input | PASS |
| T03 | Negative units (constraint violation) | PASS |

All three validation cases produced the expected results.

### Project Structure

```text
SWYNEX-Build-chronological-baseline/
│
├── practice-data.csv
├── data-dictionary.csv
├── validation-template.csv
├── SWYNEX_Task2_Chronological_Baseline.ipynb
├── baseline_predictions.csv
├── validation-results.csv
├── baseline_comparison.png
├── README.md
│
└── evidence/
    └── validation-results.png
```

### Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

### How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `SWYNEX_Task2_Chronological_Baseline.ipynb`.
5. Run the notebook cells from beginning to end.

Keep the CSV input files in the same directory as the notebook.

### Assumptions and Limitations

- The dataset represents fictional practice demand.
- The chronological split preserves the order of dates.
- Predictions are generated independently for each SKU.
- The moving average uses the last seven available training observations for each SKU.
- Only two simple baseline models were evaluated.
- The results are based on a limited holdout period and do not guarantee future forecasting performance.

### Conclusion

Through this task, I learned how to prepare and validate time-series data, perform chronological splitting, build baseline forecasting models, evaluate predictions using MAE and RMSE, and visualize forecasting results.

The Moving Average (7) baseline achieved better overall performance than the Last-Value baseline on the holdout dataset.

---

**Project:** SWYNEX ML Engineer Internship – Task 02  
**Task:** Build Chronological Baseline  
**Author:** Ankit Singh