# Monthly prediction of chronic child malnutrition with CatBoost (SIEN-HIS, Peru)

Code for the manuscript *"Monthly prediction of chronic childhood malnutrition cases using CatBoost: a district-level analysis of SIEN-HIS data in Peru"*, by Deyvi Aderly Quispe Chavez (Universidad Nacional de San Cristóbal de Huamanga, course IS-481 Scientific Research Methodology).

## Contents

| File | Description |
|---|---|
| `Prediccion_DCI_SIEN_HIS_CatBoost.ipynb` | Google Colab notebook with the full analysis |

The notebook covers, in order:

1. **Replication of the reference study** (Navarro-Guillén et al., 2026): CatBoost classifier of individual SIEN records, evaluated on 2026, with and without height and weight.
2. **District-month dataset:** aggregation of SIEN-HIS by district and month, chronic malnutrition rate, eligibility (≥ 30 assessments in t, t−1 and t−2) and verifiability of labels.
3. **Target events:** single-month rise (≥ 3 pp in t+1), persistent rise (≥ 3 pp in t+1 and t+2) and high proportion (≥ 20 % in t+1).
4. **Models:** Baseline_10 and the configurations with 3- and 6-month history.
5. **Temporal validation:** three 2025 blocks with expanding training, Top-K monthly prioritization (10 % to 40 %) and district-clustered bootstrap.
6. **Test of H1** and **confirmation in 2026** without re-selecting configurations.
7. **High-proportion study** (≥ 20 %) tested on January–June 2026.

## Data

The data are public and come from the **SIEN – Nutritional Status Information System for children and pregnant women in Peru (INS/CENAN)**, available on Peru's National Open Data Platform:
https://www.datosabiertos.gob.pe/dataset/sien-sistema-de-informaci%C3%B3n-del-estado-nutricional-de-ni%C3%B1os-y-gestantes-per%C3%BA-inscenan-23

The data files are not included in this repository. To run the notebook, download them from the link above and place them in Google Drive under `MyDrive/Investigacion_SIEN/`, following the folder structure used in the notebook.

## How to run

1. Open the notebook in Google Colab (link at the top of the notebook).
2. Mount Google Drive when asked.
3. Run the cells in order. Main libraries: Python 3, pandas, NumPy, CatBoost, scikit-learn.

## Scope

The results come from a retrospective evaluation of aggregated secondary data. They are not an individual diagnosis, an estimate of population prevalence, causal evidence or a validated real-time alert system.
