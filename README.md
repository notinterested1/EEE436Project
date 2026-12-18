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
**Repository:** https://github.com/notinterested1/EEE436Project

---

## 1. Project overview

Load shedding remains a recurring problem in Bangladesh. This project tests whether national grid information available at hour *t* can predict the load-shedding severity at hour *t + 1*.

The intended users are National Load Dispatch Centre (NLDC) engineers at Power Grid Company of Bangladesh (PGCB) and planners at Bangladesh Power Development Board (BPDB). The output is an advisory classification for decision support. It is not an automated dispatch or disconnection system.

### Prediction target

The target is calculated from PGCB’s recorded load shedding and demand at the next hour:

\[
S_{t+1} = \frac{L_{t+1}}{D_{t+1}} \times 100\%
\]

| Class | Next-hour shedding as a share of demand |
|---|---:|
| None | 0% |
| Minor | Greater than 0% and below 5% |
| Severe | 5% or higher |

The 5% severe-class boundary is a project-defined threshold. It is not an official PGCB category or an established engineering standard.

## 2. Dataset

| Item | Detail |
|---|---|
| Original source | Power Grid Company of Bangladesh (PGCB), public ERP portal |
| Demand, supply and shedding page | https://erp.powergrid.gov.bd/web/generations/view_demand_supply_loadshed_bn?page=1 |
| Generation page | https://erp.powergrid.gov.bd/w/generations/view_generations |
| Collection date | 18 November 2026 |
| Coverage | 1 January 2023 – 15 November 2026 |
| Time resolution | Hourly, Asia/Dhaka (UTC+6) |
| Raw dataset | 33,960 hourly rows |
| Model-ready dataset | 32,340 rows |
| Prepared working file | `pgcb_merged_2023_2026.csv` |
| Public dataset | https://www.kaggle.com/datasets/nafiur01/pgcb20222026 |

The final modelling rows are divided chronologically:

| Split | Period | Rows |
|---|---|---:|
| Training | 2023–2024 | 16,198 |
| Validation | 2025 | 8,546 |
| Test | 2026 | 7,596 |
| **Total** | | **32,340** |

The full dataset is not committed to this repository. See `data/README_DATA.md` and the Kaggle dataset page for data access and provenance information.

**Data licence and attribution:** The project team compiled and processed the dataset from PGCB’s public ERP portal. The report states that CC BY 4.0 applies to the team’s compilation and processing work to the extent of the team’s rights. This does not mean PGCB licensed its original records under CC BY 4.0, and the compiled dataset is not an official PGCB publication or an endorsed PGCB product. Please retain attribution to PGCB as the original data source.

## 3. Methodology

### Features

We constructed 52 features using information from hour *t* and earlier hours only. They cover:

- Current demand, supply and generation by selected fuel sources and imports.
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

The final machine-learning model was selected using the highest 2025 validation macro-F1 among the ML candidates. This selected **tuned Random Forest**. Persistence remains the principal reference benchmark; it is not the selected ML model.

Macro-F1 is the primary metric because it gives equal importance to the three classes. Severe-class recall, accuracy, class-wise precision and recall, confusion matrices, error costs and paired block-bootstrap intervals are also reported.

## 4. Main results

### Validation results (2025)

| Model | Training CV macro-F1 | Validation macro-F1 |
|---|---:|---:|
| Persistence | — | **0.866** |
| Logistic Regression | 0.862 | 0.849 |
| **Random Forest (selected ML model)** | **0.893** | **0.856** |
| XGBoost | 0.888 | 0.822 |

The 2025 validation period contains only **29 severe hours**. Therefore, severe-class validation results and model rankings should be interpreted cautiously.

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

XGBoost and Logistic Regression detected more severe hours than persistence, but they also produced more false severe alerts. Overall, the evidence shows that persistence is a very strong benchmark for this dataset. The project does not demonstrate that a machine-learning model reliably outperforms it.

## 5. Repository structure

```text
EEE436Project/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── EEE436_Group08_Final.ipynb
├── data_preparation/
│   └── scripts for collecting, merging and preparing PGCB data
├── data/
│   ├── README_DATA.md
│   └── sample_500_rows.csv
├── results/
│   ├── figures/
│   └── tables/
└── report/
    └── EEE436_Group08_Technical_Report.docx
```

The notebook generates result tables and figures when executed. Refer to the actual files in the repository for the latest directory contents.

## 6. Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/notinterested1/EEE436Project.git
cd EEE436Project

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

## 7. Running the notebook

### Kaggle

1. Open a new Kaggle notebook and upload `notebooks/EEE436_Group08_Final.ipynb`.
2. Add the project dataset: https://www.kaggle.com/datasets/nafiur01/pgcb20222026
3. Confirm that the notebook configuration points to `PGCB_Preprocessed_2022_2026_Model_Target.csv` if that is the dataset file provided in the Kaggle input.
4. Run the notebook from top to bottom.
5. Check the output directory configured in the notebook for generated figures, tables and model artefacts.

### Local execution

1. Download the prepared dataset from Kaggle.
2. Place it in the location expected by the notebook or update the data-path configuration cell.
3. Install the dependencies from `requirements.txt`.
4. Run the notebook from top to bottom in Jupyter.

The exact input and output paths are controlled by the notebook configuration. Check those settings before running locally.

## 8. Limitations and responsible use

- The dataset contains national hourly aggregates. It does not identify which districts, feeders, or consumer groups experience outages.
- The recorded PGCB values may contain measurement, reporting or cross-agency discrepancies. The model predicts the severity represented by this dataset, not necessarily the full unmet demand experienced by consumers.
- The 2025 validation year contains only 29 severe observations, which makes severe-class validation estimates uncertain.
- The 5% severe threshold is a project choice, not an official operating threshold.
- Historical performance does not establish live operational performance. Portal update delays and real-time data availability were not tested.
- The model must not automatically initiate generation dispatch or consumer disconnection. Any alert requires review by an authorised grid operator.
- Before operational use, the approach would require prospective testing on live data, regional or feeder-level evaluation, and an operator trial.

## 9. Report and citation

The accompanying technical report documents the data audit, exploratory analysis, feature engineering, leakage controls, model selection, test evaluation, uncertainty analysis, sensitivity checks and limitations.

**Original data source:** Power Grid Company of Bangladesh (PGCB), public ERP portal.  
**Software:** Python, pandas, NumPy, scikit-learn, XGBoost, SciPy, Matplotlib and Seaborn.

When reusing the compiled dataset or project outputs, cite the project repository and acknowledge PGCB as the original source of the grid records.
