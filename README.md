# DS-A5: Time-Series Rolling Evaluation Lab

## Project Overview

This project predicts daily bike rental demand
using historical data and time-series evaluation.

## Dataset

- UCI Bike Sharing Dataset
- File: day.csv
- Period: 2011–2012
- Original observations: 731
- Modeling observations: 724

Dataset source:
https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

## Models

- Persistence
- Seasonal Naive
- Random Forest Regressor

## Evaluation Methods

- Five expanding rolling windows
- 60 testing days per window
- MAE and RMSE
- Temporal data leakage checks
- Drift analysis
- Failure analysis
- 30-day rolling MAE monitoring

## Main Results

| Model | Mean MAE | Mean RMSE |
|---|---:|---:|
| Persistence | 1482.25 | 1922.45 |
| Seasonal Naive | 1705.60 | 2161.20 |
| Random Forest | 2133.40 | 2356.46 |

Persistence achieved the lowest overall error.
Random Forest performed better in the final window.

## Repository Contents

- DS_A5_Time_Series_Rolling_Evaluation.ipynb
- DS_A5_MURUN_BAT-ORGIL_Report.pdf
- DS_A5_Results.zip
- README.md

## Reproducibility

1. Download the original Bike Sharing Dataset.
2. Extract day.csv.
3. Open the notebook in Google Colab.
4. Upload day.csv.
5. Check the recorded environment and requirements.
6. Select Runtime > Run all.

Random seed: 42.

## Limitations

The dataset covers only two years.
The models use limited historical features.
Previous-day rental counts are assumed to be available.
The proposed monitoring rules require further testing.

## AI Assistance

ChatGPT was used for coding assistance,
methodological guidance, and notebook organization.
Further details are recorded in the notebook.
