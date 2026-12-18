# Dataset

## File

`processed/pgcb_merged_2023_2026.csv` is the merged hourly input used by the final project notebook.

- Rows: 33,960
- Coverage: 1 January 2023 to 15 November 2026
- Time zone: Asia/Dhaka (UTC+6)
- Resolution: hourly
- Key fields: timestamp, demand, supply, recorded load shedding, generation by selected sources, imports, data-fill flags and source-row availability flags.

The notebook constructs the model target and features from this input. The CSV in this folder is the merged input table, not the final 32,340-row modelling matrix.

## Provenance

The team collected and merged records from the Power Grid Company of Bangladesh (PGCB) public ERP portal:

- [Demand, supply and load-shedding data](https://erp.powergrid.gov.bd/web/generations/view_demand_supply_loadshed_bn?page=1)
- [Generation data](https://erp.powergrid.gov.bd/w/generations/view_generations)

Collection date recorded by the project: 18 November 2026.

This file is a team-compiled research dataset. It is not an official PGCB publication. Retain PGCB attribution when using the underlying grid records and cite this repository for the team's compilation and processing.
 
## Use in the notebook

Run Jupyter from the repository root. The final notebook searches for this file at `data/processed/pgcb_merged_2023_2026.csv`. For Kaggle or Colab, provide the same file as an input dataset.
