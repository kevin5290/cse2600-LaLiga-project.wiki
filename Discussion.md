# Discussion

## Findings

One strength of our project was evaluating predictions in match-date order. We used only information available before each match, chose predictors using the earlier matches, and evaluated both final models on the same later matches. The logistic regression results showed that four historical scoring and defending averages were enough to improve on the baseline for this test set.

The exploratory analysis helped explain why we compared different predictor sets. Home teams scored 1.453 goals per match on average, compared with 1.166 for away teams. Overall win percentage and historical average goals scored were strongly correlated (0.87 for both teams in training), motivating a reduced predictor set that removed potentially redundant information.

## Limitations and Improvements

We used data from one season and tested on 86 matches. The one-match gap in overall accuracy could change in another season. Both models also missed many actual home wins. Logistic regression missed 19 of 39, and LDA missed 17 of 39. These counts show how each model performed on the outcome we were most interested in.

Fifty of the 380 original matches lacked sufficient prior team history and were excluded. This limits the current approach for the beginning of a season. The data also showed weak individual predictor correlations with home wins and substantial overlap between outcome groups. Our historical averages cannot account for all factors affecting a match.

## Future Research

A follow-up study could train on earlier seasons and test on a later season to see whether the results hold. We could also compare the two methods using the same predictor set to better understand how much the modeling method affects performance. If catching more home wins is the priority, we could test a lower probability cutoff during validation and count how many additional wins it catches and how many false home-win predictions it adds.

Another research question could be whether we can predict home wins, draws, and away wins separately. That would let us see which outcomes are hardest to distinguish and whether recent form or venue specific performance helps.

Using data from additional seasons could also provide more historical information for early-season predictions. A future analysis could test historical shot statistics, opponent strength, or different recent-performance windows while keeping the same chronological validation approach.
