# Volleyball Player Roles Dashboard

## Purpose
An interactive NCAA women’s volleyball dashboard for comparing team roster roles and exploring the relationship between player participation and hitting percentage.

## What it shows
- Team-level share of players classified as core based on a 70% team-set threshold, with system-group medians.
- Player-level playing time and hitting percentage, with filters for conference, estimated system, position group, and minimum attacks.
- Summary counts and a descriptive correlation for the selected player sample.

The notebook notes that system labels are estimates, that the player comparison is descriptive rather than causal, and that coverage and missing values can affect comparisons.

## View and data
- [Live dashboard](https://volleyball-player-roles.onrender.com/)
- [2025 season source CSV](https://docs.google.com/spreadsheets/d/e/2PACX-1vSA_UZ6Vvm27NOMpupBS28J1DTfVL3Bxtdae8sVuwoULU3o8rFUAt0IItZ3qgwAS0b7OjrZKJ3AZqHZ/pub?gid=1399058322&single=true&output=csv)
- [View the analysis notebook](analysis.ipynb)

The notebook is designed for Google Colab and includes the Dash app code and package installation cell.

## Tools
Python, pandas, NumPy, Dash, and Plotly.
