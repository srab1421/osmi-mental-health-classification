# Explainable Machine Learning Classification of Technology Workers' Current Self-Reported Mental Health

Code for the manuscript **"Explainable Machine Learning Classification of Technology Workers' Current Self-Reported Mental Health: Uncertain Responses and Personal Mental Health Variables"**.

Turki Alonazi, Saud Alrasheedi, Majed Almutairi, Hattan Alshammari, Faleh Alshammari, Abdulrahman Alshammari, Atef Al-Gharbi. Department of Information Systems, Northern Border University, Saudi Arabia.

## What the study does

The study uses the harmonized Open Sourcing Mental Illness (OSMI) Mental Health in Tech surveys (2016–2023) to classify current self-reported mental health status.

- **Four-class task (primary):** Yes, No, Possibly, Don't Know. There are 3,300 records, split 80/20 into 2,640 training and 660 test records.
- **Binary task (secondary):** Yes vs No only. There are 2,426 records, split into 1,941 training and 485 test records.
- **Predictor configurations:** 35 predictors (including four personal mental health variables) and 31 predictors (excluding them).
- **Algorithms:** logistic regression, SVM, random forest, XGBoost, CatBoost and AdaBoost. Each is tuned with 5-fold cross-validation on macro F1.
- **Missing data:** multiple imputation with MICE (miceforest), fitted inside each training fold.
- **Evaluation:** held-out test metrics with 2,000 paired stratified bootstrap resamples. The supplementary analyses add class-specific confidence intervals, PR-AUC, calibration, a within-algorithm paired comparison and temporal validation.
- **Explanations:** permutation importance, SHAP and LIME, including LIME fidelity and stability across random seeds.

## Repository contents

| Path | Contents |
|---|---|
| `notebooks/01_Cleaning_and_Value_Harmonization.ipynb` | Value harmonization across survey years, column screening and exclusions |
| `notebooks/02_Review_of_Seven_Candidate_Items.ipynb` | Cross-year review of seven candidate questionnaire items in the annual source files |
| `notebooks/03_EDA_Imputation_and_Split.ipynb` | Duplicate checks, eligibility, descriptive analysis, the stratified train/test split and MICE imputation |
| `notebooks/04_Modeling_and_Evaluation.ipynb` | Model development, tuning, test evaluation, bootstrap, SHAP, LIME and sensitivity analyses |
| `notebooks/05_Supplementary_Analyses.ipynb` | Class-specific CIs and calibration, within-algorithm comparison, temporal validation and expanded LIME |
| `data/raw/` | The eight annual OSMI survey files (2016–2023) |
| `data/intermediate/` | Harmonized master file (input to notebook 01) and the cleaned, renamed file (input to notebook 03) |
| `data/analytical/` | The 3,300 eligible records before imputation (input to notebook 04) |
| `data/documentation/` | Column-name mapping and the lists of excluded columns (Supplementary Tables S1–S2) |
| `requirements.txt` | Package versions used in the reported runs |

## Data

The raw OSMI survey files are publicly available from Open Sourcing Mental Illness on Kaggle (<https://www.kaggle.com/osmihelp/datasets>) under a CC BY-SA 4.0 licence. Copies of the eight annual files used in this study, and the derived files, are included in `data/` under the same licence. See `data/README.md`.

## How to reproduce

The notebooks were run in Google Colab (Python 3.13), in the order below.

1. **Notebook 01** reads `data/intermediate/OSMI_2016_2023_Harmonized_Master_PreCleaning.csv`. This file contains the eight annual files aligned to a common column set; the alignment is documented in Supplementary Tables S1–S3. The notebook harmonizes response values and screens columns. Its output, with columns renamed to snake_case (`data/documentation/Column_Name_Mapping.csv`), is `data/intermediate/OSMI_2016_2023_Value_Harmonized_Renamed.csv`.
2. **Notebook 02** reviews seven candidate items directly in the annual source files (`data/raw/`).
3. **Notebook 03** reads the renamed file. It applies the eligibility rules, creates the stratified 80/20 split and runs MICE imputation. It writes `OSMI_2016_2023_Before_Imputation.csv` and `OSMI_2016_2023_Cleaned_Imputed.csv`, which includes the `dataset_split` column.
4. **Notebook 04** expects these two files in `MyDrive/OSMI_Project/` on Google Drive. It saves all models and results under `OSMI_Project/modeling_results/`; long steps save checkpoints so an interrupted session can resume.
5. **Notebook 05** only reads the saved results and writes to `OSMI_Project/results_supervisor/`.
   - Run its installation cell first, restart the session, then run the remaining cells in order.
   - Each section prints a CHECK line that must reproduce the manuscript values, for example macro F1 0.5747 for XGBoost and 0.4490 for SVM.

Notes:

- Notebooks 01–03 load their input through a Colab file-upload dialog. Notebook 01 expects the master file under the name used during the analysis (`OSMI_2016_2023_Harmonized_Master_PreCleaning نسخة التنظيف.csv`); rename the file or edit the path in its second cell.
- Some comments and printed messages in notebooks 01–03 are in Arabic. The code and outputs are unchanged from the runs reported in the manuscript.

Random seed 42 is used throughout. With the pinned package versions, refitting the selected pipelines reproduces the saved test predictions exactly.

## Requirements

```
pip install -r requirements.txt
```

## Licence

The code is released under the MIT Licence (see `LICENSE`). The OSMI data in `data/`, including the derived files, are distributed under the original CC BY-SA 4.0 licence.

## Contact

Corresponding author: Atef Al-Gharbi (atef.gharbi@nbu.edu.sa)
