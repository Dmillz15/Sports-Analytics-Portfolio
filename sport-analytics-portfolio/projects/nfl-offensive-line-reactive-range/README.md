# Reactive Range: NFL Offensive Line Movement

## Question
Does lateral movement in the Combine five-yard wave drill relate to the rate at which offensive linemen allow pressure in NFL games?

## Approach
The notebook derives distance traveled and path efficiency from 10 Hz drill tracking, then combines draft-year percentile ranks into a Reactive Range score. It compares that score with pressures allowed per 100 eligible plays for centers, guards, and tackles. Players need at least 30 eligible plays for the final comparison.

## Finding
The notebook reports a weak negative Spearman association (ρ ≈ −0.27). Players in the top Reactive Range group have a lower average pressure rate than those in the bottom group in this sample. The notebook also notes that position-specific samples are small and that the result is associative, not causal.

## Data and reproduction
The notebook references the NFL Big Data Bowl dataset on [Kaggle](https://www.kaggle.com/datasets/davinmiller/big-data-bowl-data). It uses `players.csv`, `combine_tracking.csv`, and `player_play.csv`. The dataset is not included here; add it in a Kaggle environment and follow the notebook’s path instructions.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, and SciPy.

[View the analysis notebook](analysis.ipynb)
