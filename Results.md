# Results

## Model Performance

Both models were evaluated on the same 86 matches held out for testing. Logistic regression used four predictors based on each team's historical goals scored and allowed. LDA used all ten predictors. The majority-class baseline predicted a draw or away win for every match and got 47 out of 86 correct.

<html>
<body>
<!--StartFragment-->
Held-out test metric | Logistic regression | LDA
-- | -- | --
Overall accuracy | 71.0% (61/86) | 69.8% (60/86)
Actual home wins correctly predicted | 51.3% (20/39) | 56.4% (22/39)
Actual draws or away wins correctly predicted | 87.2% (41/47) | 80.9% (38/47)

<!--EndFragment-->
</body>
</html>

## Visualizations
<img width="341" height="282" alt="image" src="https://github.com/user-attachments/assets/2729c0e5-183a-41c2-a4d7-e5af25f232b4" />
<img width="342" height="287" alt="image" src="https://github.com/user-attachments/assets/5025c323-f5b8-4617-8a66-2f7fa64795af" />

## Comparison
Both models improved on the baseline. Logistic regression got 14 more matches than the baseline, and LDA got 13 more. Logistic regression had the higher overall accuracy

- Explain which model performed better on unseen matches and why it is preferable (or whether results are similar).
- Discuss errors and performance relative to the baseline.
- Link relevant code and figures.
