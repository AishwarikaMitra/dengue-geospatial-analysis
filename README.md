# Geographical Analysis of Dengue in Selected South Indian States

A reproducible Python project reconstructing part of an earlier dengue analysis for Karnataka, Kerala, Tamil Nadu and Telangana.

## Important data provenance notice

The original Excel workbook (`Dengue.xlsx`) is no longer available. The CSV in this repository was **reconstructed from the state-year case/death values printed in an archived PDF export of the original Google Colab notebook**. It contains 28 observations (4 states × 7 reported years: 2005 and 2019–2024).

The original analysis identified the National Centre for Vector Borne Diseases Control (NCVBDC), Government of India, as the data source. However, the original workbook and its metadata could not be independently rechecked during this reconstruction. Therefore, treat the CSV as a secondary transcription of the archived output, not as a freshly downloaded or independently verified official dataset. Check every value against the original NCVBDC workbook before formal publication or reuse.

## Research questions

- How do reported dengue cases and deaths vary across the four selected states?
- How do reported case counts and deaths move together in this selected sample?
- How does the calculated case-fatality ratio (CFR) vary by state and year?

## Dataset

`data/dengue_selected_states_reconstructed.csv`

| Column | Description |
|---|---|
| `State` | State name |
| `Year` | Reported year |
| `Cases` | Reported dengue cases |
| `Deaths` | Reported dengue deaths |

Years available: 2005, 2019, 2020, 2021, 2022, 2023, 2024. The years 2006–2018 are absent; this is not a continuous annual time series.

## Methods

The notebook includes:
- data validation and descriptive statistics
- state-wise and year-wise summaries
- case and death trend plots
- case/death correlation and heatmap
- state comparison charts
- CFR calculation and visualisation

CFR is calculated as `Deaths / Cases × 100`. It is a descriptive ratio based on reported counts and should not be interpreted as an individual's probability of death.

## Forecasting limitation

The earlier notebook attempted Holt-Winters forecasts for 2025–2026. That model treated the seven observations as equally spaced, although the interval from 2005 to 2019 is 14 years. The resulting forecasts are therefore not reproduced as valid annual forecasts here. A defensible forecasting analysis requires a verified, appropriately spaced time series and model validation.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/dengue_analysis.ipynb` and run all cells.

## Source acknowledgement

Original source reported in the archived analysis: National Centre for Vector Borne Diseases Control (NCVBDC), Government of India. The source workbook is not included because it is unavailable. Please obtain and cite the exact official dataset/version before external publication.

## Reproducibility

This repository is a reconstruction from archived notebook output, not a byte-for-byte recovery of the original notebook or Excel file. All derived tables and figures should be regenerated from the included CSV.

