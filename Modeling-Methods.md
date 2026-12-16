## Logistic Regression

We used logistic regression to estimate the probability that the home team would win a La Liga match. We coded a home win as 1 and grouped draws and wins together as 0. Logistic regression was a good fit because we were predicting one or two outcomes. The model learned how much weight to give each team statistic and used a 50% cutoff to turn the estimated probability into a prediction. We compared three sets of predictors. All statistics came from matches played before the games we were predicting.

| Predictor set | Inputs |
| --- | --- |
| Full (10) | All five historical statistics for each team |
| Reduced (8) | The full set with each team’s overall win percentage removed |
| Goals only (4) | Each team’s historical average goals scored and goals allowed |


We compared the predictor sets using five rounds of validation within the 244 training matches. In each round, we trained on earlier games and checked our predictions on a later group of games. We kept matches played on the same date together. The goals-only set had the highest average validation accuracy at 61.9%, so we trained the final model on all 244 training matches using those four predictors. We then evaluated it on 86 matches we had set aside for testing.

https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/02_logistic_regression.ipynb

## Linear Discriminant Analysis (LDA)

We also used linear discriminant analysis to estimate the probability a home team would win a La Liga match. It computed centroids for both outcomes based on the features. The model creates a covariance matrix using predictors and then creates a linear decision boundary that separates win and not win. We used this model because it naturally accounts for correlation between predictors, which is important when stats such as win percentage and goals allowed correlate with each other. We compared the same three sets of predictors with this model too. We used cross validation with different partitions based on match date. LDA performed the best on the set with 10 predictors. 

https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/03_lda.ipynb
