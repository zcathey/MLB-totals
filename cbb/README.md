# Hardwood Edge — college basketball model

Live page: https://zcathey.github.io/MLB-totals/cbb/

## How it works

- `generate_cbb.py` runs in GitHub Actions (`.github/workflows/update_cbb.yml`) three times a day. GitHub's own cron ran 4-11 hours late, so since Nov 29 the workflow has no `schedule:`. Claude scheduled tasks dispatch it at 7:45 AM, 10:45 AM and 6:15 PM ET instead:
  - **7:45 AM ET** (`open`): snapshots lines, grades yesterday's picks from final scores (the 10:45 run grades too, in case this one is late).
  - **10:45 AM ET** (`picks`): snapshots lines and logs every model pick (edge of 3+ points, no data flags) for games on today's slate only (ET; the slate runs to 6 AM, so a West Coast tip after midnight counts as the night before). Tomorrow's games show on the slate but aren't logged until a picks run on game day, so a late-firing run can't freeze them with the previous day's ratings and lines.
  - **6:15 PM ET** (`late`): snapshots lines so evening games get a closing line.
- Ratings: Bart Torvik T-Rank CSV (`data/torvik.csv`, refreshed each run; the last good copy is kept if the download fails).
- Lines: The Odds API (`ODDS_API_KEY` repo secret, shared with the MLB page). About 10 credits a day.
- Hardwood ratings (`hardwood.py`): our own opponent-adjusted offense/defense efficiency and tempo, built only from this season's games. `espn.py` keeps `data/games.json` (every completed D1-vs-D1 game: points and possessions from ESPN box scores) up to date each run. Ratings are solved by weighted least squares with a light pull toward average (about 2 games' worth). Team ratings use every game equally, but the league-average pace is re-estimated from recent games (opponent-adjusted, 7-day half-life, `TEMPO_LEVEL_HALF_LIFE` in `hardwood.py`), because early-November pace ran about 2 possessions faster than now and was pushing Hardwood totals about 2 points over the market. Optional recency half-lives for the team ratings themselves (`EFF_HALF_LIFE`, `TEMPO_HALF_LIFE`) are off: in a Nov 16-Dec 5 backtest they made tempo or spread accuracy worse. Shown on the Ratings tab and as a second line on each game; picks still use Torvik.
- `data/lines_history.json`: closing line and closing total for every game, with the Torvik and Hardwood projections at the time (spread and, from Nov 23, total), used for the Hardwood vs Torvik backtest on the Picks tab.
- Picks tab > TOTALS: a game-by-game totals log (`totals_log` in `data.json`): upcoming games where either model is `total_threshold`+ from the market total, then every graded game where either model leaned, with each model's lean colored by result.
- Totals are tracking only (no picks). The Picks tab has a totals table: each model's average miss vs the closing total's, and its over/under record when its total is `total_threshold` (4) or more points from the close. Hardwood is rebuilt from games before each date, so it has history back to Nov 15; Torvik totals are saved before tip from Nov 23 on.
- Model: possessions = tempo x tempo / average tempo; points = adjusted offense x opponent adjusted defense / average efficiency x possessions / 100; home court 3 points (0 at neutral sites).
- `data/openers.json`: first line seen per game. `data/closers.json`: last line seen before tip. `data/picks.json`: logged picks, closing line value and results. Results are graded from ESPN finals (`data/games.json`) whenever the game is there, and re-graded if ESPN disagrees with an earlier grade; The Odds API scores feed is only a fallback (`final_src` says which was used).
- Neutral sites: each run reads ESPN's schedule for today and the next two days and drops home court for every game ESPN marks as a neutral site (`neutral_src` on each game says where the flag came from). `neutral.json` adds games by hand, by date, as `[away, home]` in Torvik names; either order matches, because The Odds API sometimes swaps which team is home at neutral sites.
- Home/away swaps: openers remember the home team and are flipped if the feed swaps it; closers only take team labels before tip; finals are matched by team name.
- `data/picks_hardwood.json`: Hardwood's own pick log, kept on the same rules as the Torvik log (3+ edge vs the market, no flags, logged at the picks run on game day, graded from ESPN finals, CLV vs the close) and split by market bucket and by whether Torvik also had the edge. Shown under Picks > HARDWOOD PICKS, for comparing the two models; picks and write-ups still use Torvik. Nov 15-26 were rebuilt from past `data.json` snapshots (`backfilled: true`); live logging from Nov 27.
- `analysis/latest.md`: the daily write-up shown on the Analysis tab, plus dated copies in `analysis/`.

Settings live at the top of `generate_cbb.py` (`SETTINGS`).
