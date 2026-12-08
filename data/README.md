# Data

## Source and licence

The OSMI Mental Health in Tech Survey data are collected and published by Open Sourcing Mental Illness (OSMI). The original files are available on Kaggle: <https://www.kaggle.com/osmihelp/datasets>.

The data are released under the Creative Commons Attribution-ShareAlike 4.0 International licence (CC BY-SA 4.0). The copies and derived files in this folder are shared under the same licence, with attribution to OSMI. All responses are anonymous.

## Contents

| Folder | File | Description |
|---|---|---|
| `raw/` | `OSMI_2016.csv` … `OSMI_2023.csv` | Annual survey files as downloaded |
| `intermediate/` | `OSMI_2016_2023_Harmonized_Master_PreCleaning.csv` | 3,439 records from the eight years, aligned to a common column set (input to notebook 01) |
| `intermediate/` | `OSMI_2016_2023_Value_Harmonized_Renamed.csv` | Value-harmonized file with 42 snake_case columns (input to notebook 03) |
| `analytical/` | `OSMI_2016_2023_Before_Imputation.csv` | The 3,300 eligible records before imputation (output of notebook 03, input to notebook 04) |
| `documentation/` | `Column_Name_Mapping.csv` | Original question text and the renamed column for each of the 42 columns |
| `documentation/` | `S1_Columns_Excluded_Over_80_Percent_Blank.csv` | Columns excluded because more than 80% of cells were blank |
| `documentation/` | `S2_Columns_Excluded_After_Cross_Year_Review.csv` | Columns excluded after the cross-year review |

Notebook 03 also writes `OSMI_2016_2023_Cleaned_Imputed.csv`, the same 3,300 records completed with the first MICE replicate and labelled with the `dataset_split` column.
