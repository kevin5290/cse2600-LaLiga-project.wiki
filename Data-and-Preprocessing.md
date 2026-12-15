## Data Source and Relevance

We used match results from the 2024–2025 Spanish La Liga season, obtained from [Football-Data.co.uk](https://www.football-data.co.uk/), specifically the [2024–2025 La Liga CSV](https://www.football-data.co.uk/mmz4281/2425/SP1.csv). The [original CSV](https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/data/laliga_2024_25.csv) contained 380 matches, 20 teams, and 119 columns, with one observation per match.

The dataset is relevant because match dates, team names, final scores, and outcomes allow us to reconstruct what each team had accomplished before its next match. It provides actual recorded match results rather than simulated observations. We checked the required fields for missing values, verified that results used the expected H, D, and A labels, and found no duplicate match keys based on date, home team, and away team. These checks support its suitability for our analysis, although they do not independently verify every record against official league results.

## Source Variables and Response

We selected six of the original 119 columns based on their relevance to constructing historical performance statistics.

| Source variable | Description |
| --- | --- |
| `Date` | Date the match was played |
| `HomeTeam` | Home team |
| `AwayTeam` | Away team |
| `FTHG` | Full-time home goals |
| `FTAG` | Full-time away goals |
| `FTR` | Full-time result: H (home win), D (draw), A (away win) |

The binary response variable, `home_win`, equals 1 for a home win and 0 for a draw or away win. The six source fields are not six model predictors: dates and team names identify historical matches, while goals and results are used to construct historical statistics. Current-match scores and results are not used as predictors because they are unavailable before the match. Other fields, such as current-match shots and corners, and betting odds were outside the scope of our historical-performance analysis.

## Exploratory Data Analysis

### Match Outcomes and Home-Field Advantage

| Outcome | Matches | Percentage |
| --- | ---: | ---: |
| Home win | 169 | 44.47% |
| Draw | 97 | 25.53% |
| Away win | 114 | 30.00% |

![Match outcome distribution](https://raw.githubusercontent.com/kevin5290/cse2600-LaLiga-project/main/figures/eda_match_outcomes.png)

Home teams won more frequently than away teams, but home wins represented less than half of all matches. Home teams also scored an average of 1.453 goals per match, compared with 1.166 for away teams. This difference of approximately 0.287 goals motivated including historical home and away performance in the candidate predictors. These descriptive findings do not establish that playing at home causes a team to win.

![Distribution of goals scored by venue](https://raw.githubusercontent.com/kevin5290/cse2600-LaLiga-project/main/figures/eda_home_away_goals.png)

### Variation Between Teams

![Full-season win percentages by team](https://raw.githubusercontent.com/kevin5290/cse2600-LaLiga-project/main/figures/eda_team_win_percentages.png)

Full-season win percentages varied considerably. Barcelona won 73.68% of its matches, whereas Valladolid won 10.53%. This variation motivated using historical team performance rather than treating every team as equally likely to win. These season-wide figures are descriptive only and were not used as model inputs, because they include outcomes that would not have been known earlier in the season.

## Historical Predictor Construction

We converted match dates to datetime values, sorted observations chronologically, and created separate home and away team records containing goals scored, goals allowed, and whether the team won. For a given match, we used only records from dates strictly before that match.

For each of the two teams, we calculated five statistics:

| Historical statistic | Home predictor | Away predictor |
| --- | --- | --- |
| Overall win proportion | `home_win_pct` | `away_win_pct` |
| Mean goals scored per match | `home_avg_goals_for` | `away_avg_goals_for` |
| Mean goals allowed per match | `home_avg_goals_against` | `away_avg_goals_against` |
| Win proportion over previous five matches | `home_recent_win_pct` | `away_recent_win_pct` |
| Win proportion at relevant venue | `home_venue_win_pct` | `away_venue_win_pct` |

Overall win proportion uses all prior matches; recent form uses the five most recent matches. Venue-specific performance uses previous home matches for the home team and previous away matches for the away team. Win proportions range from 0 to 1, while goal averages are measured in goals per match.

Both teams had to have played at least five earlier matches and at least one earlier match at the relevant venue. We excluded 50 matches for insufficient historical information rather than assigning an artificial zero to missing statistics. This left 330 eligible matches.

As a check, we inspected Mallorca versus Sociedad on September 17, 2024. Mallorca had won one of its previous five matches and scored three goals across those games, giving a prior win proportion of 0.20 and an average of 0.60 goals scored. Only dates before September 17 contributed to these values.

## Chronological Train/Test Split

| Partition | Matches | Percentage of eligible matches |
| --- | ---: | ---: |
| Training | 244 | 73.94% |
| Testing | 86 | 26.06% |
| Total | 330 | 100% |

We used an approximately 75/25 chronological split, with April 6, 2025 as the first test date. All matches on the cutoff date were assigned to the test set so that the training and testing periods did not share dates.

This is more representative of predicting future matches than randomly splitting the season. The models use training-period data for model development and predictor-set selection. Results from earlier test dates may contribute to the historical predictors for later test matches, because our task is sequential next-match prediction, not predicting every match for the remaining season at a single fixed date. No result from the predicted match or a later match enters its own predictors.

## Training-Set EDA and Predictor Selection

We examined summary statistics, predictor correlations, and boxplots separated by the binary response using only the 244 training observations.

![Training predictor correlation matrix](https://raw.githubusercontent.com/kevin5290/cse2600-LaLiga-project/main/figures/eda_predictor_correlations.png)

Individual correlations with `home_win` were weak in magnitude (0.074 to 0.189). For example, historical home goals scored had a correlation of 0.170, while historical away goals scored had a correlation of -0.189. These directions are consistent with stronger home attacking performance and weaker opposing attacking performance being associated with home wins. However, the boxplots showed considerable overlap between the two outcome classes, so no individual predictor clearly separated home wins from non-wins.

Some predictors were strongly correlated with one another. Overall win proportion and average goals scored had a correlation of 0.87 for both teams. Overall and venue-specific win proportions were also strongly related (0.83 for home and 0.79 for away). This suggested that some predictors may contain overlapping information.

We therefore prepared three common candidate predictor sets for comparison:

| Set | Number of predictors | Included statistics |
| --- | ---: | --- |
| Full | 10 | All historical statistics |
| Reduced | 8 | All except overall home and away win proportions |
| Goals only | 4 | Average goals scored and allowed for each team |

The reduced set removes two potentially redundant predictors; the goals-only set tests whether a simpler representation is sufficient. These EDA observations motivate the comparison but do not determine the best set. Predictor-set selection and final classification performance are addressed on the Modeling Methods and Results pages.

## Final Processed Dataset

The exported [laliga_processed.csv](https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/data/laliga_processed.csv) contains 330 observations and 15 columns: three match identifiers, one binary response, ten candidate predictors, and one train/test assignment column. We checked that the exported values were finite, that win proportions were between 0 and 1, that goal averages were nonnegative, and that the saved file had no missing values or duplicate match keys.

The dataset provides both modeling notebooks with the same observations, predictors, and train/test assignment so that logistic regression and LDA can be compared consistently.

## Code and Exhibits

- [Data preparation and EDA notebook](https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/notebooks/01_data_eda.ipynb) — full preprocessing code, descriptive statistics, home-versus-away goal boxplot, team win percentages, training correlation matrix, and outcome-grouped predictor boxplots.
- [Original dataset](https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/data/laliga_2024_25.csv)
- [Processed dataset](https://github.com/kevin5290/cse2600-LaLiga-project/blob/main/data/laliga_processed.csv)
- [Home](https://github.com/kevin5290/cse2600-LaLiga-project/wiki)
