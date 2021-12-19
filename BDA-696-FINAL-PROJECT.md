# INTRODUCTION
* **Database**: [Baseball.sql](https://teaching.mrsharky.com/data/baseball.sql.tar.gz)
* **Tools**: Python
* **Purpose**: Predict which wins the baseball game based on each team’s past performance data.
* **Goal**: Selected features for getting the optimal model.
***
# STEPS
## Step 1: Select Feature Candidates
These are the baseball statistics I selected and used for feature extraction:
* Final Score
* Batting Average
* Plate Apperance Per Strikeout
* Single: A batter hits the ball and reaches first base without the help of an intervening error or attempt to put out another baserunner.
* Double: A batter hits the ball and reaches second base without the help of an intervening error or attempt to put out another baserunner.
* Triple: A batter hits the ball and reaches third base without the help of an intervening error or attempt to put out another baserunner.
* Walk to Strikeout: How many strikeouts a pitcher record for each walk he allows
* Ground to Flyout: A flyout occurs when a batter hits the ball in the air (not including balls designated as line drives) and an opposing defender catches it before it hits the ground or fence.
* On-Base Percentage: How frequently a batter reaches base per plate appearance
* Slug Percentage: Total number of bases a player records per at-bat. The formula for slugging percentage is: (1B + 2Bx2 + 3Bx3 + HoneRunx4)/AB
* [On-Base Plus Slugging](https://en.wikipedia.org/wiki/On-base_plus_slugging): On-base percentage and slugging percentage to get one number that unites the two. It's meant to combine how well a hitter can reach base, with how well he can hit for average and for power.
* Win Percentage

## Step 2: Feature Extraction

Our data is from the team_batting_counts and team_pitching_counts tables. There are same statistics in these two tables but the statistics in team_batting_counts and team_pitching_counts table are for the offense team and defense team separately. Each feature I have is for home team and away team. Every game has two teams, and if I want to compare their performance, I need to make both teams have the same features. We need to use both teams' historical performance to predict which wins the current game. We chose to calculate the performance statistics of the past 100 days and 20 days because 100-day is a relatively long period, which is more historical, while 20-day is relatively short, which is more recent. I think a statistic may reflect a team's power differently when it's calculated from different periods of time in the past. 
For example：
1. "Final Score" - I need it in both teams (the home team and the away team), and for each team, I need the average Final Score in the past 100 and 20 days. So eventually I calculated these features for the Final Score:
    * home_final_score_100
    * away_final_score_100
    * home_final_score_20
    * away_final_score_20
2. “Batting Average" - There are Batting Averages from either offense or defense's perspective, and I need them in both teams, and for each team, I need the averages of the past 100 and 20 days. So eventually I calculated these features for the Batting Average:
    * home_off_batting_avg_100
    * home_def_batting_avg_100
    * away_off_batting_avg_100
    * away_def_batting_avg_100
    * home_off_batting_avg_20
    * home_def_batting_avg_20
    * away_off_batting_avg_20
    * away_def_batting_avg_20

## Step 3: Feature Engineering
1. Feature ranking: I used p-value, t-value, difference-with-mean to rank features, and sorted them from best to worst.
2. Feature correlation: I calculated the Pearson Correlation Coefficient and 2-D binned difference-with-mean for each pair of features.

## Step 4: Model Performance Improvements
I used 3 models (Logistic Regression, Random Forest, Best Tree), and 4 types of scoring (accuracy, roc_auc, precision, average_precision) to evaluate and compare the models' performance.
I used both Cross-Validation and Split-Data-Test to produce the scores
I first used all feature candidates to train the models, recorded their scores. Then removed a few worst ones from the training feature set. Then train the models again and see if the performance got improved. I repeated this cycle several times until it reached the point where the performance seemed not getting better.

Below are my results.

***
# RESULTS
## Cross Validation
| |logistic_regression|random_forest|best_tree|
|---|---|---|---|
|accuracy|0.696279|0.680287|0.691053|
|roc_auc|0.770120|0.742136|0.749994|
|average_precision|0.791755|0.752833|0.748114|
|precision|0.708124|0.696341|0.690355|
## Split by Date 2010-08-20
| |logistic_regression|random_forest|best_tree|
|---|---|---|---|
|accuracy|0.701424|0.689489|0.691374|
|roc_auc|0.776301|0.751349|0.756093|
|average_precision|0.790256|0.752745|0.750593|
|precision|0.719852|0.708762|0.688513|