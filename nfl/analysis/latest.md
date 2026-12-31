# Week 17 — Thursday, Dec 31

**No play tonight.** Ravens at Bengals is QB-flagged, and the market has run hard against the model's side. The model has Baltimore +10.7 of value (BAL +10.5, model CIN +0.2). Lamar Jackson is out for the season, and Brissett has started only 5 of the 15 games behind Baltimore's rating. The line has gone from CIN −7 to −11.5 this week. The total has no edge (model 52.2, market 51.5).

> **⚠️ Live lines are down: `lines.status` is "error 401", with 0 Odds API credits left.** The page is showing nflverse's line (CIN −10.5, 51.5). There's no best-price data, and the page's open and close for this game are both from a Monday-night snapshot (−10, 51.5). The market numbers below come from published odds, not the feed.

Data: today's 8 AM picks run fired at 3:28 PM ET, 7½ hours late. At about 2 hours old, it was fresh enough that I didn't start another run. A rerun wouldn't have fetched lines anyway. Nothing was logged, because the game is flagged. Written about 5:30 PM ET, before inactives (6:45 PM).

---

## Results since Monday's write-up

**No logged picks to grade.** NYG–DET was flagged, so nothing was logged. For the record, Detroit won 17-10. The backtest grades the flagged DET −7 edge as a push. At the page's −7.5 close, the Giants side would have covered. The game went under 50.5, with 27 points.

## Running record (logged picks)

| | W-L | CLV (page) | Beat close |
|---|---|---|---|
| Spreads | 15-9 | −0.06 | 3 of 24 |
| Totals | 7-9 | 0.00 | 6 of 16 |
| Agrees | 3-4 (1-4 spreads, 2-0 totals) | — | — |
| Against | 7-8 (4-1 spreads, 3-7 totals) | — | — |
| Flat | 12-6 (10-4 spreads, 2-2 totals) | — | — |

The record is unchanged at 22-18 over 40 picks, with none pending. CLV is still about zero, so the 15-9 spread record is mostly variance. The buckets are by hand, as before: `record` has no flat bucket, and totals carry no market tag. (Correction: `record` has spreads beating the close at 0.125, which is 3 of 24. Monday's file said 2.)

## Backtest (Weeks 4–16, closing lines)

| | ATS | O/U |
|---|---|---|
| All edges | 63-49-4 (56%) | 41-41 (50%) |
| Clean (no QB flag) | 32-23-3 (58%) | 25-24 (51%) |
| QB-flagged | 31-26-1 (54%) | 16-17 (48%) |

Monday added one flagged push (NYG–DET) and no totals edges. Clean spread edges are still the only line clearly above break-even (52.4%).

---

## Ravens at Bengals, 8:15 PM ET (Paycor Stadium, outdoors) — QB-flagged, market against, no play

| | Model | Market | Edge | Move |
|---|---|---|---|---|
| Spread | CIN +0.2 (BAL by 0.2) | CIN −11.5 (DK, Bovada) / −10.5 (nflverse) | 10.7–11.7 toward BAL | about 4.5 toward CIN since Sunday's open |
| Total | 52.2 | 51.5 | 0.7 over | flat |

**Why it's flagged.** Baltimore's rating is built from Lamar Jackson (5 starts), Brissett (5), Huntley (4) and Fagnano (1). Jackson hurt his right thumb on the first play at Buffalo on Nov. 1 and had surgery. Jesse Minter ruled him out for the season on Monday, and Brissett starts tonight and in Week 18 ([Yardbarker, Dec 29](https://www.yardbarker.com/nfl/articles/ravens_rule_lamar_jackson_out_for_the_season_after_five_games/s1_17668_44772434)). The 10.7-point "edge" mostly measures how different this Ravens team is from the one in its ratings.

**The market has gone the other way, hard.** SI has CIN −7 at Sunday night's open, −8.5 Monday, −10.5 Tuesday, and −11.5 (−108) at DraftKings Thursday morning. 89% of moneyline bets and 52% of spread bets are on Cincinnati ([SI, Dec 31](https://www.si.com/betting/ravens-vs-bengals-odds-continue-massive-shift-ahead-of-thursday-night-football-in-nfl-week-17-01mb64jtqtjq)). Ball Exclusives quotes a 1.5 DraftKings open, which must be the lookahead line from before Week 16 ([Ball Exclusives, Dec 31](https://ballexclusives.com/bengals-now-favored-by-11-5-over-the-ravens-after-major-line-move/)). Bovada is also at 11.5 ([The Rx, Dec 31](https://www.therx.com/nfl/ravens-bengals-prediction-nfl-week-17-2026/58469/)).

The 4.5-point move has a clear cause. It isn't Jackson, who has been out since November. Left tackle Ronnie Stanley, safety Kyle Hamilton and both top corners are out. Baltimore is also eliminated (SI, same link). By the framework, this would be a pass even without the flag. The page tags it "against" from a stale −10 → −10.5 nflverse move, which understates it.

**Injuries** (final reports, all listed out, no questionables):
- **Ravens:** LT Ronnie Stanley (ankle), S Kyle Hamilton (groin), CB Marlon Humphrey (stinger), CB Chidobe Awuzie (neck).
- **Bengals:** CB Dax Hill (concussion), G Dalton Risner (illness), DE Shemar Stewart (knee), DE Cedric Johnson (shoulder), LB Swayze Bozeman (neck). Joe Burrow (rib), Chase Brown (ankle) and Samaje Perine (knee) practiced fully and have no designation ([SportsBettingDime, Dec 31, 2:35 PM ET](https://www.sportsbettingdime.com/news/nfl/final-ravens-vs-bengals-injury-reports-updates-on-joe-burrow-chase-brown-kyle-hamilton-more/)).

Baltimore is missing three starters in the secondary against Burrow and Ja'Marr Chase. That's the matchup the market is pricing and the model can't see. Cincinnati losing two edge rushers and a guard helps Brissett some, but it doesn't offset that.

**Total.** There's no edge: the model has 52.2 and the market 51.5 (DK and Bovada, −110/−112). Cincinnati's defense ranks 30th by the model and Baltimore's secondary is depleted, so the market isn't missing an obvious over.

**Weather.** It'll be cold and calm: 33°F at kickoff, wind SE at 2 mph, 0% rain ([WeatherQB, updated 9:40 AM ET](https://weatherqb.com/nfl/game/ravens-at-bengals-dec-31/)). The NWS has partly cloudy skies, a low near 30 and calm wind ([Cincinnati Enquirer via Yahoo](https://sports.yahoo.com/nfl/articles/cold-bengals-ravens-game-see-115227240.html)). No weather effect on the total.

**Best numbers.** None from the feed. Published: CIN −11.5 (−108) / BAL +11.5 (−112) at DraftKings, and the same at Bovada. Over/under 51.5 (−110 at DK). nflverse has CIN −10.5, 51.5.

---

## Data notes

- **The Odds API key is out of credits** (`error 401`, `credits_remaining: 0`). Monday's write-up warned it was at 18. The last live-line snapshot was Monday night (Dec 29, 04:57 UTC). Since then, the page has used nflverse lines, with no book prices or best numbers. The **Sunday slate gets no live opens or closes, and no CLV against real books**, until the quota resets or the plan is upgraded. The key is shared with the MLB and CBB pages, which are spending most of it. This needs attention before Sunday's 8 AM run.
- **The 8 AM picks run fired at 3:28 PM ET.** Tuesday's and Wednesday's also ran mid-afternoon (3:41 and 3:08 PM ET). Late runs still log picks before kickoff on game days like today, but on Sundays a run this late would miss the 1 PM games.
- **The page's open and close for BAL–CIN are the same stale snapshot (−10, 51.5).** Tonight's 7 PM `late` run will have no live lines to record, so this game's close will be the nflverse line.
- **Totals still have no market tag** in `picks.json`, and `record` has no "flat" bucket. The buckets above are by hand.
- **Inactives weren't out** when this was written. All of both teams' listed injuries are already ruled out, so there are no game-time decisions to watch.
