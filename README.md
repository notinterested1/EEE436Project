# One-Hour-Ahead Load-Shedding Severity Forecasting for Bangladesh’s National Grid

**EEE436(1) — Introduction to Machine Learning · Societal Impact ML Project**  
Department of Electrical and Electronic Engineering, East West University  
**Fall 2026 · Group 08 — Team Prometheus**

| Member | Student ID |
|---|---|
| Tahmid Abdullah Inan | 2023-2-80-001 |
| Md Nafiur Rahman | 2023-2-80-003 |
| Moumita Saha | 2023-3-80-095 |

**Instructor:** Dr. Fakir Mashuque Alamgir, Associate Professor

---

## 1. Project overview

This project evaluates whether national grid information available at hour *t* can predict load-shedding severity at hour *t + 1* in Bangladesh.

The intended users are National Load Dispatch Centre (NLDC) engineers at Power Grid Company of Bangladesh (PGCB) and planners at Bangladesh Power Development Board (BPDB). The output is an advisory classification for decision support. It is not an automated dispatch or disconnection system.

### Prediction target

The target is calculated from recorded load shedding and demand at the next hour:

\[
S_{t+1} = \frac{L_{t+1}}{D_{t+1}} \times 100\%
\]

| Class | Next-hour shedding as a share of demand |
|---|---:|
| None | 0% |
| Minor | Greater than 0% and below 5% |
| Severe | 5% or higher |

The 5% severe-class boundary is a project-defined threshold, not an official PGCB category or an established engineering standard.

## 2. Dataset

| Item | Detail |
|---|---|
| Original source | Power Grid Company of Bangladesh (PGCB), public ERP portal |
| Demand, supply and shedding page | [PGCB ERP](https://erp.powergrid.gov.bd/web/generations/view_demand_supply_loadshed_bn?page=1) |
| Generation page | [PGCB generation data](https://erp.powergrid.gov.bd/w/generations/view_generations) |
| Collection date | 18 November 2026 |
| Coverage | 1 January 2023 – 15 November 2026 |
| Time resolution | Hourly, Asia/Dhaka (UTC+6) |
| Merged input file | `data/processed/pgcb_merged_2023_2026.csv` |
| Input rows | 33,960 |
| Model-ready rows | 32,340 |
| Kaggle dataset | [PGCB 2022–2026 dataset](https://www.kaggle.com/datasets/nafiur01/pgcb20222026) |

The merged input file is included in this repository. The model-ready rows are produced after target alignment, feature construction and removal of rows that cannot be used for modelling.

The modelling rows are divided chronologically:

| Split | Period | Rows |
|---|---|---:|
| Training | 2023–2024 | 16,198 |
| Validation | 2025 | 8,546 |
| Test | 2026 | 7,596 |
| **Total** | | **32,340** |

The team compiled and processed the records from PGCB’s public ERP portal. The data file is a project-compiled dataset, not an official PGCB publication or an endorsed PGCB product. Acknowledge PGCB as the original source when reusing the data.

See [data/README.md](data/README.md) for the file description and provenance notes.

## 3. Methodology

### Features

The notebook constructs 52 features from hour *t* and earlier hours only. They cover:

- Current demand, supply, generation by selected fuel sources and imports.
- Lagged values at 1, 2, 24 and 168 hours.
- Demand–supply gap.
- Current and recent load-shedding history.
- Recent severity history.
- Calendar features for daily, weekly and seasonal patterns.

Coal was examined during exploratory data analysis but excluded from the main model because its relationship with severe shedding was unstable across years. Sparse or late-starting sources were also excluded.

### Temporal validation and leakage controls

- Training: 2023–2024.
- Validation: 2025.
- Final test: 2026.
- A one-hour boundary exclusion was used between temporal splits.
- Expanding-window time-series cross-validation was used within the training period.
- Preprocessing and model fitting were restricted to the relevant training data.
- The 2026 test period was kept out of model selection and tuning.

### Models compared

1. Majority-class baseline.
2. Persistence baseline: predict the next hour’s class as the current hour’s class.
3. Logistic Regression.
4. Random Forest.
5. XGBoost.

The final machine-learning model was selected using the highest 2025 validation macro-F1 among the ML candidates. The selected ML model was **tuned Random Forest**. Persistence remains the principal reference benchmark; it is not the selected ML model.

Macro-F1 is the primary metric because it gives equal importance to the three classes. Severe-class recall, accuracy, class-wise precision and recall, confusion matrices, error costs and paired block-bootstrap intervals are also reported.

## 4. Main results

### Validation results (2025)

| Model | Training CV macro-F1 | Validation macro-F1 |
|---|---:|---:|
| Persistence | — | **0.866** |
| Logistic Regression | 0.862 | 0.849 |
| **Random Forest (selected ML model)** | **0.893** | **0.856** |
| XGBoost | 0.888 | 0.822 |

The 2025 validation period contains only **29 severe hours**. Severe-class validation results and model rankings should therefore be interpreted cautiously.

### Locked test results (2026)

| Model | Test macro-F1 | Test accuracy | Severe recall |
|---|---:|---:|---:|
| Persistence | 0.9140 | 0.9126 | 0.9200 |
| Logistic Regression | 0.9041 | 0.9031 | 0.9489 |
| **Random Forest (selected ML model)** | **0.9153** | **0.9140** | **0.9223** |
| XGBoost | 0.9108 | 0.9097 | 0.9511 |

Random Forest achieved the highest machine-learning macro-F1 point estimate on the 2026 test set. However, the paired moving-block bootstrap did not establish a reliable macro-F1 improvement over persistence:

- Random Forest minus persistence macro-F1: **+0.0013**, 95% interval **[−0.0017, 0.0042]**.
- Random Forest minus persistence severe recall: **+0.0021**, 95% interval **[−0.0038, 0.0081]**.

XGBoost and Logistic Regression detected more severe hours than persistence, but they also produced more false severe alerts. Overall, persistence is a very strong benchmark for this dataset. The project does not demonstrate that a machine-learning model reliably outperforms it.

## 5. Repository structure

```text
EEE436Project/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── EEE436_Group08_Final.ipynb
│   ├── README.md
│   └── archive/
│       └── eee436-draft-04.ipynb
├── data/
│   ├── README.md
│   └── processed/
│       └── pgcb_merged_2023_2026.csv
└── results/
    └── README.md
```

The consolidated notebook contains the data preparation, feature engineering, model training, validation, test evaluation, sensitivity analysis and reporting cells. The older draft is retained under `notebooks/archive/` for reference. Generated figures, tables and the results archive are written under `results/` and are not committed by default.

## 6. Setup and local execution

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/notinterested1/EEE436Project.git
cd EEE436Project

python -m venv .venv

# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

Open `notebooks/EEE436_Group08_Final.ipynb` and run the notebook from top to bottom in one kernel session. Start Jupyter from the repository root so the relative data and results paths resolve correctly.

The notebook reads `data/processed/pgcb_merged_2023_2026.csv` when run from the repository root. It also checks common Kaggle and Colab input locations. When running on Kaggle, attach or upload a copy of this same CSV file as notebook input.

Generated files are saved to:

- `results/eee436_outputs/figures/`
- `results/eee436_outputs/tables/`
- `results/eee436_outputs/run_manifest.json`
- `results/eee436_results.zip`

The run manifest records the input file hash, package versions, split configuration and key modelling settings.

## 7. Limitations and responsible use

- The dataset contains national hourly aggregates. It does not identify which districts, feeders or consumer groups experience outages.
- PGCB records may contain measurement, reporting or cross-agency discrepancies. The model predicts the severity represented by this dataset, not necessarily the full unmet demand experienced by consumers.
- The 2025 validation year contains only 29 severe observations, which makes severe-class validation estimates uncertain.
- The 5% severe threshold is a project choice, not an official operating threshold.
- Historical performance does not establish live operational performance. Portal update delays and real-time data availability were not tested.
- The model must not automatically initiate generation dispatch or consumer disconnection. Any alert requires review by an authorised grid operator.
- Before operational use, the approach would require prospective testing on live data, regional or feeder-level evaluation and an operator trial.

## 8. Report and citation

The course technical report is submitted separately and is not included in this repository.

**Original data source:** Power Grid Company of Bangladesh (PGCB), public ERP portal.  
**Software:** Python, pandas, NumPy, scikit-learn, XGBoost, SciPy, Matplotlib and Seaborn.

When reusing the compiled dataset or project outputs, cite this project repository and acknowledge PGCB as the original source of the grid records.
