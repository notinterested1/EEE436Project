# One-Hour-Ahead Electricity Load-Shedding Severity Classification in Bangladesh

**EEE436(1) Introduction to Machine Learning · Societal Impact ML Project**
Department of Electrical and Electronic Engineering, East West University · Instructor: FMA

**Group 08 — Team Prometheus**

| Member | Student ID |
|---|---|
| Tahmid Abdullah Inan | 2023-2-80-001 |
| Md Nafiur Rahman | 2023-2-80-003 |
| Moumita Saha | 2023-3-80-095 |

Repository: https://github.com/notinterested1/EEE436Project

---

## 1. Problem statement

Load shedding (planned electricity cuts when supply cannot meet demand) is a recurring burden on households, farms and industry in Bangladesh, and press reports describe it falling unevenly, with rural areas carrying more of it. The national dispatch centre (NLDC, run by PGCB) has little structured short-horizon guidance on when severe shedding is coming.

**Task.** Using only information available at hour *t*, classify the severity of national load shedding at hour *t + 1* into four classes. Severity is load shedding divided by demand at the target hour:

| Class | Load shedding / demand |
|---|---|
| No shedding | 0 % |
| Low | > 0 % to 2 % |
| Moderate | > 2 % to 5 % |
| High | > 5 % |

The 2 % and 5 % boundaries are project-defined, not official PGCB categories.

**Intended user:** NLDC / PGCB dispatch engineers and BPDB planners. The model is advisory only; it must not decide disconnections.

## 2. Dataset

| Item | Detail |
|---|---|
| Original publisher | Power Grid Company of Bangladesh (PGCB), public ERP portal |
| Source pages | https://erp.powergrid.gov.bd/web/generations/view_demand_supply_loadshed_bn?page=1 and https://erp.powergrid.gov.bd/w/generations/view_generations |
| Collected | Scraped with Python on **18 November 2026** (the two pages merged on the hourly timestamp) |
| Coverage | 1 January 2022 – 15 November 2026, hourly, Asia/Dhaka (UTC+6) · 42,661 rows |
| Prepared file | `PGCB_Preprocessed_2022_2026_Model_Target.csv` (merge flags, quality flags and next-hour target added by `data_preparation/`) |
| Kaggle copy | https://www.kaggle.com/datasets/nafiur01/pgcb20222026 |
| Licence / terms | The portal states no open-data licence in the material available to the team. Data are used for non-commercial academic work with attribution to PGCB. |
| Personal data | None (aggregate national grid statistics) |

The full CSV is **not** committed to this repository; see `data/README_DATA.md` and the Kaggle link above. `data/sample_500_rows.csv` is a small permitted sample.

## 3. Method in brief

- **Features** (hour *t* and earlier only): demand, supply, generation by fuel, imports, current shedding share, lags (1, 3, 24 h), rolling means/standard deviations (3 h, 24 h), demand–supply gaps, merge-time quality flags and cyclic calendar terms of the target hour.
- **Temporal split:** 2022–2024 train · 2025 validation · 2026 test. A one-hour embargo is applied at every boundary and cross-validation uses expanding-window `TimeSeriesSplit` with a gap, so no future information reaches training.
- **No leakage:** imputation, scaling and encoding are fitted inside the training folds only; the test year is not used for selection or tuning.
- **Methods compared:** a *Previous-Hour Naive* reference rule, then Logistic Regression (baseline), Decision Tree, Random Forest, AdaBoost and XGBoost, each tuned with `RandomizedSearchCV` (scoring = macro-F1, same budget for every model).
- **Metrics:** macro-F1 (primary), accuracy, balanced accuracy, class-wise precision/recall, High-severity recall, ROC / precision–recall curves, calibration, error-cost analysis and paired day-block bootstrap intervals.

## 4. Main results

Validation / cross-validation (2025), identical protocol for every method:

| Method | Role | CV macro-F1 | Validation macro-F1 | Validation accuracy |
|---|---|---:|---:|---:|
| Previous-Hour Naive | Naive baseline | 0.825 | 0.816 | 0.911 |
| Logistic Regression | ML baseline | 0.584 | 0.514 | 0.639 |
| Decision Tree | Comparative | 0.811 | 0.782 | 0.907 |
| Random Forest | Comparative | 0.817 | 0.771 | 0.883 |
| **AdaBoost** | **Selected ML model** (highest CV macro-F1) | **0.819** | 0.809 | 0.907 |
| XGBoost | Advanced | 0.761 | 0.795 | 0.909 |

Locked 2026 test (selected model vs naive rule):

| Method | Accuracy | Macro-F1 | High-severity recall |
|---|---:|---:|---:|
| Previous-Hour Naive | 0.864 | 0.837 | 0.920 |
| AdaBoost (selected) | 0.862 | 0.835 | 0.917 |

**What this shows.** On this data the best machine-learning model does **not** beat the simple "same class as the previous hour" rule: shedding is highly persistent, so the current state already carries most of the information. The classroom models therefore demonstrate what hourly national data can and cannot predict; they do not "solve" load shedding. Logistic Regression is clearly the weakest because the classes are defined by a ratio and thresholds that a linear model cannot capture well.

Full tables are written to `results/tables/` and all figures to `results/figures/` when the notebook runs.

## 5. Repository structure

```
EEE436Project/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── EEE436_Group08_Final.ipynb      # executed notebook, outputs visible
├── data_preparation/                   # scraping and merging scripts
├── data/
│   ├── README_DATA.md                  # source links, scrape date, access note
│   └── sample_500_rows.csv             # small sample only
├── results/
│   ├── figures/                        # final figures used in the report
│   └── tables/                         # result tables (CSV)
└── report/
    └── EEE436_Group08_Technical_Report.docx   # technical report (+ PDF)
```

## 6. Setup

Python 3.10 or newer.

```bash
git clone https://github.com/notinterested1/EEE436Project.git
cd EEE436Project
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## 7. How to run

**On Kaggle (recommended, about 12–18 minutes):**
1. Create a new notebook and upload `notebooks/EEE436_Group08_Final.ipynb`.
2. Add the dataset https://www.kaggle.com/datasets/nafiur01/pgcb20222026 (it contains `PGCB_Preprocessed_2022_2026_Model_Target.csv`).
3. Choose **Run All** (the notebook finds the file under `/kaggle/input` automatically).
4. Outputs appear in `/kaggle/working/pgcb_results/` (`figures/`, `tables/`, `models/`).

**Locally:** place `PGCB_Preprocessed_2022_2026_Model_Target.csv` in a folder, set the data path in the configuration cell, then run the notebook top to bottom with `jupyter notebook`.

Set `PGCB_FAST_TEST=1` in the environment for a quick smoke test with a tiny search budget (numbers will differ).

## 8. Reproducibility

- Random seed fixed (`RANDOM_STATE = 42`); the split is chronological and documented in the notebook.
- Library versions are in `requirements.txt`; the notebook writes a run manifest.
- No private or restricted data are stored in this repository.

## 9. Ethics and limitations

- The data are a **national hourly aggregate**: no district, feeder or urban/rural information, so the population most affected by shedding is invisible to the model.
- The training years contain merge-time forward-filled values and a few corrupted readings; these are flagged, counted and reported.
- Only 29 High-severity hours occur in the 2025 validation year, so validation is a weak basis for tuning thresholds.
- The model is for decision support only; every alert needs confirmation by an NLDC engineer.
- Before any real use it would need prospective testing on live data, zone-level evaluation and an operator trial.

## 10. Citation and acknowledgement

Data: Power Grid Company of Bangladesh (PGCB), public ERP portal. Libraries: scikit-learn, XGBoost, pandas, NumPy, SciPy, Matplotlib and Seaborn.
