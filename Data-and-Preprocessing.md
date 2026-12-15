We used the 2024-2025 Spanish La Liga match results from Football-Data.co.uk. The original dataset contained 380 matches, 20 teams, and 119 columns. Each row represented one match. We retained six source fields: the match date, home team, away team, home goals, away goals, and final result. We found no missing values in those fields and no duplicate matches. The recorded scores and results let us build team histories and check the outcome of each prediction.
We coded a home win as 1 and a draw or away win as 0. For each match, we calculated five statistics for each team using matches from earlier dates:
- Overall win percentage
- Average goals scored
- Average goals allowed
- Win percentage over the previous five matches
- Venu-specific win percentage, using home matches for the home team and away matches for the away team
