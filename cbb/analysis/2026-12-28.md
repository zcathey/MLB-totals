# CBB — Monday, Dec 28, 2026

**Card: Tarleton St. −9 (play). Jackson St. +33.5 is a lean only.** Three more Torvik edges are market-against passes.

**Best bet: Tarleton St. −8.5 (ESPN BET −110) vs West Florida, 8:00 PM ET.** Torvik (−12.0) and the Torvik ×1.2 shadow log both like Tarleton. The line has moved 1.5 points toward them with no injury news I could find, and it's a short home favorite rather than a big road dog. Hardwood (−8.4) calls it a fair line, so this is a small edge. Best-bet record: **17-16-2** ([ledger](best_bets.md)).

*Every pick is still a paper trade. Torvik's preseason priors should be mostly washed out by now, but the "agrees" bucket we play is 89-86-7 (avg CLV +0.13, 23.6% beat the close), and that record doesn't support real money yet. Ratings are fresh (uploaded 7:46 AM ET today). The picks run [finished cleanly](https://github.com/zcathey/MLB-totals/actions/runs/52329364936). **Odds API: only 22 credits left**, see Notes.*

---

## Yesterday (Dec 27)

There were no games, picks or best bet because of the holiday break. The last graded picks were Dec 23. The ledger has no pending rows.

**Running record (Torvik log), unchanged since Dec 23**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 360-325-12 | +0.27 | 32.8% |
| Agrees | 89-86-7 | +0.13 | 23.6% |
| Against | 150-154-3 | +0.23 | 29.9% |
| Flat | 121-85-2 | +0.45 | 45.2% |

Side logs: Hardwood 416-404-16 (+0.13 CLV), Torvik ×1.2 53-55-4 (+0.01).

---

## Today's card

Five Torvik picks are logged. Two are "agrees":

| Pick | Best price | Tip (ET) | Torvik | Hardwood | Move |
|---|---|---|---|---|---|
| **Tarleton St. −9** | −8.5 ESPN BET −110 | 8:00 PM | −12.0 | −8.4 | −7.5 → −9 |
| Jackson St. +33.5 | +34.5 BetRivers −118 | 7:00 PM | −28.4 | −34.0 | −34.5 → −33.5 |

**Tarleton St. −9 (play).** Torvik's edge is exactly 3.0 at −9 and 3.5 at ESPN BET's −8.5, so shop for the −8.5. West Florida (4-11, Torvik #350) is in its first Division I transition season. Tarleton (9-5) won 83-76 at Stetson on Dec 21 ([BVM Sports](https://bvmsports.com/2026/12/21/tarleton-state-mens-basketball-beats-stetson-83-76-on-road/)). I found no injury news for either team. Searches turned up only schedule and simulation pages ([TeamRankings](https://www.teamrankings.com/ncaa-basketball/matchup/argonauts-texans-2026-12-28/simulation)). The game is on campus in Stephenville, so it isn't a neutral site. The catch is that Hardwood has −8.4, so only one of our two models sees an edge.

**Jackson St. +33.5 (lean, not a play).** This one meets the rule (5.1 edge, a 1-point move toward Jackson St.), but it's a 33-point road dog, the model's weakest spot. Hardwood (−34.0) also sees no edge. It's a home game in Oxford, and I found no current injury news for either side. Small stakes at most. The best number is +34.5 at BetRivers, at −118.

---

## Logged but passing (market against)

| Pick | Edge | Move | Hardwood |
|---|---|---|---|
| Louisiana Monroe +27.5 | 8.4 | −25.5 → −27.5 | −18.8 (agrees) |
| Campbell +18.5 | 3.9 | −16.5 → −18.5 | −14.8 (agrees) |
| Cornell +15.5 | 3.7 | −13.5 → −15.5 | −8.5 (agrees) |

All three are road dogs where both models like the dog but the market moved 2 points the other way. I couldn't find news explaining any of the moves. ULM's 8.4 edge is the largest on the board, but at 27.5 points it's the profile that keeps losing.

Near misses: Gardner Webb +29.5 (Torvik 2.9, Hardwood 3.8; it's in Hardwood's log as "agrees") and Incarnate Word +36.5 (Torvik 2.9).

---

## Notes

- **Odds API credits: 22 left**, down from 48 at yesterday's picks run (about 26 used in four runs). At this rate the key covers maybe three more runs: tonight's late run, tomorrow's open, and possibly tomorrow's picks. **Top up the key today** or tomorrow's picks and closing lines may be missing.
- **Duplicate picks runs again.** Two `picks` runs fired today, 37 seconds apart ([run 1](https://github.com/zcathey/MLB-totals/actions/runs/52329364936), [run 2](https://github.com/zcathey/MLB-totals/actions/runs/52329474261)). This task dispatched the first. Some other scheduled task is also dispatching at 10:45. Turning it off would save credits.
- **Unmatched team: `Miss Valley St Delta Devils`** (at Texas Tech, 7:30 PM ET, no projection). Suggested alias for `ALIASES` in `generate_cbb.py`: `'miss valley st': 'Mississippi Valley St.'`. I didn't edit the script.
- **Neutral sites:** None today. Every game on the card is on campus, and I made no changes to `neutral.json`.
- **Totals (tracking only):** Charleston Southern at Old Dominion has Torvik 6.2 under 146 and Hardwood 5.6 under, with no tempo flag. It's worth watching but not unusual.
