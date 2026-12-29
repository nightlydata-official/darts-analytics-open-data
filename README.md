
# Darts Analytics Open Data (Darts Nightly)

Weekly PDC darts hold and break, doubles by target, checkout odds, Order of Merit and win model data. Updated every week from the live data on [dartsnightly.com](https://dartsnightly.com/data-license?utm_source=github).

Last update: **2026-12-29** · 29 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/darts-analytics-open-data/main/data/"
df = pd.read_csv(base + "players.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/darts-analytics-open-data", "players")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/darts-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/darts-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/darts-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.25319077
- Live JSON API: https://dartsnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### players
Player directory: participant_id (the key used in every other table), name, nickname, nationality (ISO code, GB-ENG style for the home nations), whether he or she holds a PDC Tour Card, and the Darts Nightly page. Covers every player who appears in the other tables. Plain identifiers, no biographies or photos.

- `data/players.csv` (5104 rows, 6 columns)

Live JSON: https://dartsnightly.com/api/open?part=players

### player-seasons
Our leg- and dart-level metrics per player per PDC season (season = the year the season starts; 0 = career since our leg data begins) and scope (all events, tv = televised, floor = non-televised): legs won on and against the throw (hold %, break %), deciding legs, darts per leg won, legs won in 12/15/18 darts, comeback wins, the distribution of visits by scoring band, our dart-level double hit rate (any double attempted) and the clutch double rate in deciding legs. Raw match statistics (averages, 180s, checkout % as published by the PDC) are not included.

- `data/player-seasons.csv` (26602 rows, 37 columns)

Live JSON: https://dartsnightly.com/api/open?part=player-seasons

### player-splits
The same derived metrics split by tournament series, by stage (tv / floor) and by match format (legs / sets), for the current season and the career, for every player with at least 20 legs tracked in the split.

- `data/player-splits.csv` (20845 rows, 38 columns)

Live JSON: https://dartsnightly.com/api/open?part=player-splits

### player-doubles
Every player's doubles, dart by dart: attempts, hits and hit % on each double (D1 to D20 and the bull, DB) per season, with the rank of the double by attempts (1 = favourite double) and by hits. Computed by us from the throw-by-throw data since 2024.

- `data/player-doubles.csv` (16259 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=player-doubles

### player-throw-splits
Legs played and won on the throw and against the throw per player and season, with leg win % and darts per leg won in each case.

- `data/player-throw-splits.csv` (25786 rows, 8 columns)

Live JSON: https://dartsnightly.com/api/open?part=player-throw-splits

### percentiles
Percentile (0-100, 100 = best) of every qualified player in each of our derived metrics, per season (0 = career) and scope, with the value, the sample and the population of qualified players. Minimum samples as on the site: 100 legs for hold and break %, 15 deciding legs, 50 legs won for darts per leg and 15-dart legs, 100 double attempts, 20 clutch attempts.

- `data/percentiles.csv` (35618 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=percentiles

### leaderboards
Top 25 per derived metric for the current season and the career, all events and televised events, qualified players only.

- `data/leaderboards.csv` (667 rows, 8 columns)

Live JSON: https://dartsnightly.com/api/open?part=leaderboards

### league-doubles
Every double across the whole PDC circuit per season: darts thrown at it, hits, hit % and its share of all double attempts. Which doubles the professionals go for and which they actually hit.

- `data/league-doubles.csv` (84 rows, 6 columns)

Live JSON: https://dartsnightly.com/api/open?part=league-doubles

### throw-advantage
The value of throwing first, per season, televised vs floor and legs vs sets format: legs, the leg win % of the player on the throw (hold %), the same in deciding legs, average darts in legs won and the share of legs won in 15 darts or fewer.

- `data/throw-advantage.csv` (11 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=throw-advantage

### leg-lengths
How long legs are: the number of legs won with each dart count (9 = a nine-darter) per season, televised vs floor, from our leg data since 2024.

- `data/leg-lengths.csv` (212 rows, 4 columns)

Live JSON: https://dartsnightly.com/api/open?part=leg-lengths

### checkout-by-score
For every score left from 2 to 170 at the start of a visit: how many visits started there in professional play, how often the player checked out in that visit, how often he bust, the fewest darts needed and the standard route. From the throw-by-throw data since 2024 (all PDC events).

- `data/checkout-by-score.csv` (169 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=checkout-by-score

### tournament-editions
Every PDC tournament edition since 1992 with our aggregates: winner and runner-up, matches, players, the match average across all matches with an average, total 180s, nine-darters, 170 checkouts, 100+ checkouts, whitewashes, one-point (deciding-leg or set) wins, the longest match in legs, debutants and nationalities. Averages before 2023 cover only the majors with published draw averages.

- `data/tournament-editions.csv` (3059 rows, 27 columns)

Live JSON: https://dartsnightly.com/api/open?part=tournament-editions

### series-records
All-time records of every tournament series (World Championship, World Matchplay, Premier League, European Tour, Players Championship and the rest): editions, first and last season, match average, 180s, nine-darters, 170 checkouts, the best match average and the best final average.

- `data/series-records.csv` (43 rows, 12 columns)

Live JSON: https://dartsnightly.com/api/open?part=series-records

### roll-of-honour
Every winner of every series edition: winner, runner-up, final score, the winner's age on the day and his title number in that series.

- `data/roll-of-honour.csv` (2508 rows, 13 columns)

Live JSON: https://dartsnightly.com/api/open?part=roll-of-honour

### titles
Our classification of PDC titles (the rule used on every Darts Nightly page): one row per final won that counts, with kind = major (World Championship, Masters 2013+, Premier League, UK Open, World Matchplay, World Grand Prix, European Championship, Grand Slam, Players Championship Finals) or tour (European Tour, Players Championship, World Series). Development and Challenge Tour, Women's Series, youth, team events and Premier League nights are excluded.

- `data/titles.csv` (1002 rows, 7 columns)

Live JSON: https://dartsnightly.com/api/open?part=titles

### age-records
Youngest and oldest champions, finalists, players and match winners, overall on television and per series (top 20 each), with the age in years on the day.

- `data/age-records.csv` (4829 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=age-records

### set-comebacks
Every set-format match won from two or more sets down in our leg data (2024 onward plus the live season), with the sequence of set winners.

- `data/set-comebacks.csv` (21 rows, 15 columns)

Live JSON: https://dartsnightly.com/api/open?part=set-comebacks

### head-to-head
Head-to-head record of every pair of players who have met at least five times in PDC events since 1992: matches, wins, legs, finals and televised meetings, and the date of the latest meeting (player_a has the lower id).

- `data/head-to-head.csv` (6739 rows, 12 columns)

Live JSON: https://dartsnightly.com/api/open?part=head-to-head

### milestones-next
The next career milestone for every player active in the last 365 days on each counter (180s, matches, wins, legs won, titles, televised titles, nine-darters, 170 checkouts): current total, next milestone and how many to go.

- `data/milestones-next.csv` (8724 rows, 6 columns)

Live JSON: https://dartsnightly.com/api/open?part=milestones-next

### order-of-merit-history
Our month-by-month reconstruction of the PDC two-year Order of Merit since 1995 (top 64 each month): ranking money and position, rebuilt from the prize for each stage reached and the drop-off rules. It is an estimate: see order-of-merit-accuracy.

- `data/order-of-merit-history.csv` (22881 rows, 5 columns)

Live JSON: https://dartsnightly.com/api/open?part=order-of-merit-history

### order-of-merit-peaks
Every player's best position in our reconstructed Order of Merit, when he first reached it, how many months he spent there and months at No. 1.

- `data/order-of-merit-peaks.csv` (3695 rows, 6 columns)

Live JSON: https://dartsnightly.com/api/open?part=order-of-merit-peaks

### order-of-merit-dropoff
Money dropping off: for each ranked player and each of the next 24 months, the ranking money leaving his total that month, the cumulative amount, the money he would keep with no new prizes and the rank that would give him.

- `data/order-of-merit-dropoff.csv` (5900 rows, 7 columns)

Live JSON: https://dartsnightly.com/api/open?part=order-of-merit-dropoff

### order-of-merit-accuracy
How close our reconstruction is to the official two-year Order of Merit today, per ranked player: our reconstructed money, the number of events counting and the absolute error in %.

- `data/order-of-merit-accuracy.csv` (236 rows, 5 columns)

Live JSON: https://dartsnightly.com/api/open?part=order-of-merit-accuracy

### predictions
Every pre-match win probability our model has published, frozen at first sight (never edited afterwards), with the result and the Brier score once the match is played. Probability is for player 1.

- `data/predictions.csv` (86 rows, 16 columns)

Live JSON: https://dartsnightly.com/api/open?part=predictions

### predictions-backtest
Walk-forward backtest of the win-probability model on every televised PDC match since 2015 (each probability uses only matches played before it), with the result and the Brier score.

- `data/predictions-backtest.csv` (8958 rows, 10 columns)

Live JSON: https://dartsnightly.com/api/open?part=predictions-backtest

### model-calibration
Calibration of the win-probability model (walk-forward, 2017 onward) in 5-point bins of the favourite's probability, for all, televised and floor matches: matches, mean predicted and observed win rate.

- `data/model-calibration.csv` (32 rows, 5 columns)

Live JSON: https://dartsnightly.com/api/open?part=model-calibration

### upsets
Every match won by the player our model gave less than a 30% chance (walk-forward probabilities), with the winner's probability and its rank among the upsets of that event.

- `data/upsets.csv` (17135 rows, 13 columns)

Live JSON: https://dartsnightly.com/api/open?part=upsets

### tournament-odds
Our tournament simulations (10,000 runs) for televised events in progress: each player's probability of reaching each stage and of winning.

- `data/tournament-odds.csv` (309 rows, 9 columns)

Live JSON: https://dartsnightly.com/api/open?part=tournament-odds

### order-of-merit-projection
The Order of Merit projected to the end of the event in progress from the same simulations: money now and expected, rank now and expected, and the chance of finishing No. 1, top 16, top 32 and top 64.

- `data/order-of-merit-projection.csv` (150 rows, 13 columns)

Live JSON: https://dartsnightly.com/api/open?part=order-of-merit-projection


## Point-in-time and versions

- Data as of: **2026-12-29T17:50:50Z** (time of this export, UTC). Each table reflects Darts Nightly's live data at that moment; the most recent data refresh behind these tables was 2026-12-29T17:49:44.117Z (per table: `datapackage.json`, field `data_as_of`).
- Model version: `win-prob:nightly-v2; backtest:2026-12-23; sims:10000 runs; code 70ab03d5` (model identifiers published by the site's open API and the short hash of the site code in production when the export ran). The same value is in `datapackage.json` (`model_version`).
- This GitHub / Hugging Face / Kaggle copy is **overwritten every week** and current-season tables are recomputed, so figures can change between weeks (late corrections, model retraining). For point-in-time research (backtests, reproducible papers) use the **monthly Zenodo versions**: each one is frozen, never edited, and has its own DOI (all versions: https://doi.org/10.5281/zenodo.25319077).
- Game, match and fight times: `start_utc` and `end_utc` are ISO 8601 UTC. `end_utc` is filled only from a recorded time (never estimated) and is empty when unknown or when the game has not finished.
  - start_utc: Match start in UTC to the second: the start time on the official match record when present, otherwise the time of the first visit recorded by our live match centre (from 2025-10-29), otherwise the scheduled start (to the minute); null when no time is known, as for most matches before 2025.
  - end_utc: Time of the last visit (the match-winning checkout) recorded by our live match centre, to the second, for finished matches it tracked from 2025-10-29 onward; null for earlier or untracked matches and for matches not finished.
  - `set-comebacks`: end_utc filled in 13 of 21 rows (earliest 2025-12-18)
  - `predictions`: end_utc filled in 78 of 86 rows (earliest 2026-12-16)
  - `predictions-backtest`: end_utc filled in 903 of 8958 rows (earliest 2025-11-21)
  - `upsets`: end_utc filled in 2220 of 17135 rows (earliest 2025-10-29)

## How to cite
DOI: [10.5281/zenodo.25319077](https://doi.org/10.5281/zenodo.25319077) (Zenodo, always resolves to the latest version)


> Source: Darts Nightly, dartsnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Darts Nightly with a link to https://dartsnightly.com.
Full terms: https://dartsnightly.com/data-license

```bibtex
@dataset{darts_analytics_open_data,
  title     = {Darts Analytics Open Data (Darts Nightly)},
  author    = {Darts Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://dartsnightly.com/data-license},
  doi       = {10.5281/zenodo.25319077}
}
```

## Notes

- Metrics are computed by Darts Nightly from public game data; definitions and methods are on https://dartsnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Only numbers computed by Darts Nightly: leg-level and dart-level aggregates, tournament and series aggregates, our reconstruction of the two-year Order of Merit, our win-probability model and simulations. Raw match statistics, visit-by-visit and dart-by-dart records from third parties are not redistributed.
- Coverage: results since 1992; leg, visit and dart data since 2024 (all PDC events); averages before 2023 only for the majors with published draw averages.
- Player and tournament names identify the players and events only; this dataset is independent and not affiliated with the Professional Darts Corporation (PDC), the WDF or any organiser.
