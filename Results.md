# Results

## Model Performance

Both models were evaluated on the same 86 matches held out for testing. Logistic regression used four predictors based on each team's historical goals scored and allowed. LDA used all ten predictors. The majority-class baseline predicted a draw or away win for every match and got 47 out of 86 correct.

<html>
<body>
<--StartFragment-->
Held-out test metric | Logistic regression | LDA
-- | -- | --
Overall accuracy | 71.0% (61/86) | 69.8% (60/86)
Actual home wins correctly predicted | 51.3% (20/39) | 56.4% (22/39)
Actual draws or away wins correctly predicted | 87.2% (41/47) | 80.9% (38/47)

<--EndFragment-->
</body>
</html>

## Visualizations
<img width="341" height="282" alt="image" src="https://github.com/user-attachments/assets/2729c0e5-183a-41c2-a4d7-e5af25f232b4" />

Logistic regression. Rows show actual outcomes and columns show predicted outcomes. The model correctly identified 20 home wins and 41 draws or away wins. It missed 19 home wins and predicted a home win six times when the match ended in a draw or an away win.

<img width="342" height="287" alt="image" src="https://github.com/user-attachments/assets/5025c323-f5b8-4617-8a66-2f7fa64795af" />

LDA. With the same row and column order, the model correctly identified 22 home wins and 38 draws or away wins. It missed 17 home wins and predicted a home win nine times when the match ended in a draw or an away win.

## Comparison
Both models improved on the baseline. Logistic regression got 14 more matches than the baseline, and LDA got 13 more. Logistic regression had the higher overall accuracy by one match. LDA caught two additional home wins, while making three additional false home-win predictions.

We preferred LDA for identifying home wins because it correctly predicted 22 of 39, compared with 20 of 39 for logistic regression. That preference depends on how much we value catching home wins relative to avoiding false home-win predictions. The models also used different predictor sets, so the comparison reflects each method together with its selected inputs.

https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/01_data_eda.ipynb
https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/02_logistic_regression.ipynb
https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/03_lda.ipynb

- Explain which model performed better on unseen matches and why it is preferable (or whether results are similar).
- Discuss errors and performance relative to the baseline.
- Link relevant code and figures.
