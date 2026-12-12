# NFL Combine and Early-Career Success

## Question
Can NFL Combine measurements help identify prospects who record more starts early in their careers?

## Approach
The notebook joins player, Combine, and career-outcome tables, then focuses on the 2023 draft class. It compares logistic regression, random forest, and gradient boosting across repeated stratified cross-validation. Feature sets include Combine measurements, then position, then position plus three supplied NGS scores. A separate regression comparison predicts the number of starts and includes a median-only baseline.

## Finding
For Combine measurements alone, mean ROC-AUC is around 0.59. The expanded set that adds position and NGS scores reports mean ROC-AUC values around 0.78–0.80. Since that set contains information beyond Combine measurements, the improvement cannot be attributed to Combine data alone. The notebook also reports that its median baseline has lower mean absolute error than the tested regression models.

## Data and reproduction
The notebook expects `players.csv`, `combine_results.csv`, and `player_career_successes.csv` in the working directory. Those source files were not part of the uploaded materials, so the notebook is not self-contained yet. Add the permitted source data before running it.

## Tools
Python, pandas, NumPy, Matplotlib, and scikit-learn.

[View the analysis notebook](analysis.ipynb)
