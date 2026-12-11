# LA Crime Forecasting

Predicting next week's crime count in each of Los Angeles's 21 police areas using five years of public LAPD crime data.

**Individual project for CSCI 3360 (Data Science), University of Georgia.** Code was written with help from an AI coding assistant; I guided the methods and wrote the interpretation of each result.

## Data

[Crime Data from 2020 to Present](https://data.lacity.org/d/2nrs-mtv8), City of Los Angeles Open Data Portal: 1,004,894 crime reports (2020–2024), 28 columns.

The CSV is too large to store on GitHub. To re-run the notebook, download it from the portal and save it as `crime_data_LA.csv` in the same folder.

## What I did

1. **Cleaned the raw records.** Parsed dates, set impossible victim ages (0 or below) to missing, grouped invalid victim-sex codes as "Unknown," and removed coordinates of 0 that fall outside LA.
2. **Built a weekly dataset.** Aggregated crimes into counts per police area per week (5,460 area-weeks), filling in weeks with no crimes as 0.
3. **Explored the data.** Looked at missing values, top crime types, crime by area, year, month, weekday, and hour, rolling averages, and an area-by-year heatmap.
4. **Engineered features.** Previous-week counts (lags), 4- and 8-week rolling averages, a 4-week rolling standard deviation, week of year, and area indicators.
5. **Modeled and compared.** Linear regression and a small neural network (TensorFlow/Keras) against two baselines: last week's count and each area's historical average. Used a time-based split so no future data leaked into training: train 2020–2022, validate 2023, test 2024.

## Results

| Model | Validation MAE (2023) | Test MAE (2024) |
|---|---|---|
| Baseline: previous week | 22.4 | 16.7 |
| Baseline: historical average | 22.9 | 85.0 |
| **Linear regression** | **17.1** | 25.6 |
| Neural network | 17.4 | 37.3 |

*MAE = average error in crimes per area-week.*

## Key findings

- **Linear regression was the best model on 2023**, cutting average error by about 24% compared with predicting last week's count. The neural network performed about the same, so the extra complexity didn't help.
- **Recent history and location matter most.** Lag and rolling-average features carry most of the signal, and areas differ a lot (Central averages about 267 crimes per week, Foothill about 127).
- **The 2024 data is incomplete.** Weekly totals fall sharply after March 2024. On March 7, 2024, LAPD moved to a new records management system and this legacy dataset stopped receiving new records, so the drop reflects missing reports, not a real halving of crime. This is why every model's test accuracy dropped and the simple previous-week baseline did best on 2024.

## Tools

Python · pandas · NumPy · matplotlib · seaborn · scikit-learn · TensorFlow/Keras · Jupyter Notebook
