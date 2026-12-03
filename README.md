# F1 Tyre Degradation Analysis – Bahrain GP 2021

This project analyzes how tyre compounds and race progression affect lap times in the 2021 Bahrain Grand Prix using Python, FastF1, and Pandas.

## Overview

- Data is obtained from the FastF1 library for the 2021 Bahrain GP race session.
- We clean and process lap data, focusing on key features:
  - `Driver`
  - `LapNumber`
  - `Compound`
  - `LapTime`
  - `Position`
- Exploratory visualizations show:
  - Lap time distributions by tyre compound
  - Position changes of drivers over the race
  - Lap time trends over stints

## Regression Analysis

- A linear regression model quantifies the effect of lap number and tyre compound on lap times.
- Coefficients show:
  - Lap times generally decrease as the race progresses due to fuel burn-off.
  - Soft tyres degrade fastest, Medium and Hard tyres are more consistent.

## Key Insights

- Soft tyres: fast at start, degrade quickly → slower over long stints.
- Medium tyres: balanced performance.
- Hard tyres: consistent, sometimes faster on average over the race.

## Libraries Used

- [FastF1](https://theoehrly.github.io/Fast-F1/) – F1 telemetry and race data
- Pandas – Data manipulation
- Matplotlib & Seaborn – Visualizations
- Scikit-learn – Regression modeling

## Version 2: Improved Model

- Cleaned the data: removed lap 1, pit in/out laps, non-green-flag laps and outliers (1,027 to 831 laps).
- Engineered 12 features, including tyre age, compound-specific degradation, team and driver.
- R² improved from 0.19 to 0.85 on the test set (0.82 average in 5-fold cross-validation), with a mean absolute error of about 0.4 s per lap.
