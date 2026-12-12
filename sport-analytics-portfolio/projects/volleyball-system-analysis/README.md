# Volleyball System Analysis

## Purpose
Analyzes NCAA Division I women’s volleyball season data to build position and participation benchmarks and identify evidence consistent with different team systems.

## Data and workflow
The notebook obtains three 2025 CSV files when they are not already present: player-season, team-season, and player-match data. It calculates player roles and participation measures, summarizes team and player patterns, and creates tables and figures under `volleyball_outputs/`.

## Reproduction notes
The source data URLs are embedded in the notebook. The notebook currently sets `CLEAN_OUTPUTS_BEFORE_RUN = True`, which removes its existing `volleyball_outputs/` folder before rebuilding it. Save any files from that folder elsewhere before rerunning.

## Tools
Python, pandas, NumPy, and Matplotlib.

[View the analysis notebook](analysis.ipynb)
