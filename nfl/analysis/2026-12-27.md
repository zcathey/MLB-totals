# Week 16 — Sunday, Dec 27

**No plays today.** The only clean edge is **49ers–Chiefs over 47**, which was logged. The page shows the total as flat, but Covers has it down a point from a 48 open. That makes it market-against, so it's a pass. The other four edges today (Falcons +3.5, Dolphins +4, Cardinals +7.5, Patriots–Jets over 41) are all QB-flagged. In two of them the model also has the wrong starter listed.

Data: the 8 AM picks run hadn't fired by 8:41 AM ET, and the data was from last night's 7:04 PM `late` run. I started a picks run, and it finished in under a minute. SF–KC over 47 was logged at 8:42 AM lines. Lines OK (26 events, 8 books per game, 50 credits left). Written about 9:00 AM ET, before inactives (11:30 AM ET for the 1 PM games).

---

## Results since Friday morning's write-up

| Pick | Market | Line | Close (page / nflverse) | CLV | Result |
|---|---|---|---|---|---|
| Packers +3.5 at CHI | flat | +3.5 | +3.5 / +3.5 | 0.0 | **W**, CHI 21-19 |
| Bills–Broncos under 52.5 | flat* | 52.5 | 52.5 / 53.5 | 0.0 / −1.0 | **W**, 44 total |

- **Packers +3.5 won.** Chicago won by 2. The model's biggest edge of the week cashed, at no CLV either way.
- **The BUF–DEN under won, but it was the wrong side of the move.** I called it a pass on Friday because the total had already gone 49.5 → 52.5 before the page's first snapshot. It went under anyway. nflverse closed it at 53.5, so against the close it's −1.0 CLV. The page's own close (52.5, 2:15 PM ET) shows 0.0. *It's logged as flat because the page never saw the move.
- **Flagged games, no logged picks:** Seahawks 20, Rams 13. Bengals 41, Colts 23 (CIN −10 covered easily). Commanders 17, Vikings 10. None had an edge at its threshold.

## Running record (logged picks)

| | W-L | CLV (page) | Beat close |
|---|---|---|---|
| Spreads | 15-9 | −0.06 | 2 of 24 |
| Totals | 7-8 | 0.00 | 6 of 15 |
| Agrees | 3-4 (1-4 spreads, 2-0 totals) | — | — |
| Against | 7-8 (4-1 spreads, 3-7 totals) | — | — |
| Flat | 12-5 (10-4 spreads, 2-1 totals) | — | — |

That's 22-17 over 39 graded picks, with one pending (SF–KC over 47). CLV is still about zero. The record is beating closing lines in its results, not in its numbers, and at 39 picks that's mostly variance. Flat spreads are 10-4. Agrees spreads are 1-4. Both samples are too small to read anything into. The buckets are by hand. `record` has no flat bucket, and totals carry no market tag.

## Backtest (Weeks 4–16, closing lines; Week 16 through Saturday)

| | ATS | O/U |
|---|---|---|
| All edges | 62-47-3 (57%) | 41-38 (52%) |
| Clean (no QB flag) | 32-23-3 (58%) | 25-23 (52%) |
| QB-flagged | 30-24 (56%) | 16-15 (52%) |

This week added GB +3.5 (clean, W) and PHI +6.5 (flagged, W) on the spread side, plus the BUF–DEN under (clean, W). Clean spread edges are still the only line clearly above break-even (52.4%). Totals edges are a coin flip, clean or not.

---

## 49ers at Chiefs, 4:25 PM ET (Arrowhead, outdoors) — logged over, pass

| | Model | Market (page open) | Edge | Move |
|---|---|---|---|---|
| Spread | SF −0.8 | SF −3 (−3) | 2.2 toward KC | 0 |
| Total | 52.2 | 47 (47) | 5.2 over | 0 page / 1 down at Covers |

**Where the edge comes from.** It's a meeting of the model's No. 1 and No. 3 teams. SF has the best offense by yards per play (6.45). KC is 4th on offense and 3rd on defense, and Mahomes has started all 14. The model projects 26.5–25.7.

**Why it's a pass.** [Covers](https://www.covers.com/nfl/weather-report-week-16-2026) (updated 3:59 AM ET) has the total at 47, **down 1 from a 48 open**. The page's first snapshot (Dec 22) was already at 47. That's the same blind spot that made BUF–DEN look flat on Friday. Read by the framework, the market moved against the over. There's also a model-blind reason for the move. **The 49ers are without WR Mike Evans (Achilles), WR Deebo Samuel (shoulder), G Dominick Puni (knee) and CB Deommodore Lenoir (knee).** LB Dre Greenlaw and RB Isaac Guerendo are questionable ([49ers Webzone, Dec 25](https://www.49erswebzone.com/articles/206511-chiefs-injury-report-samuel-others/)). Losing two top receivers and a starting guard is exactly what a team-level yards-per-play model can't see.

**Chiefs:** DE Felix Anudike-Uzomah (elbow) and DT Omarr Norman-Lott (knee, illness) are out. C Creed Humphrey (knee) is questionable. Mahomes, Rashee Rice and Trey Smith were full participants Friday (same link). I didn't find Purdy on the report, and Mac Jones was limited (ankle) as the backup.

**Weather:** about 47°F, wind 0–5 mph, dry ([Covers](https://www.covers.com/nfl/weather-report-week-16-2026)). There's no weather case against the over. The case against it is personnel.

**Best numbers** (feed): over 47 (−117, Pinnacle), under 47.5 (−108, BetMGM). SF −2.5 (−115, DraftKings), KC +3 (−120, ESPN BET).

---

## QB-flagged games with edges (never plays)

**Buccaneers at Falcons, 1:00 PM (dome) — model ATL +3.5, edge 9.6, against (3 → 3.5).** The rating is Penix's. He's on IR (shoulder), and **Daniel Jones makes his first Falcons start**, off the practice squad. **Bijan Robinson (knee) and Drake London (concussion) are out**, along with DB Billy Bowman ([WJCL, Dec 27](https://www.wjcl.com/article/atlanta-falcons-roster-moves-buccaneers-injuries/74797356)). For Tampa, S Antoine Winfield Jr. and RB Bucky Irving are out, and LB Alex Anzalone and T Justin Skule are questionable ([Buccaneers.com, Dec 25](https://www.buccaneers.com/news/buccaneers-falcons-injury-report-dec-25-winfield-jr-and-irving-ruled-out)). The 9.6 edge is almost entirely the model not knowing who's playing.

**Chargers at Dolphins, 1:00 PM (outdoors) — model MIA +4, edge 5.2, flat.** The page lists Kyle McCord, but **Malik Willis starts**. Jeff Hafley confirmed it Wednesday ([DolphinsTalk](https://dolphinstalk.com/2026/12/jeff-hafley-miami-dolphins-press-conference-chargers-week-16/)), and Willis had no game status after full practices ([Chargers.com, Dec 25](https://www.chargers.com/news/dolphins-injury-report-week-16-2026)). **Dolphins out:** S Zayne Anderson, WR Jalen Reagor, G Jonah Savaiinaea. **Chargers out:** WR Tre' Harris, LB Daiyan Henley, T Isaiah World. TE David Njoku is questionable (same link). Weather: 78°F, wind 2–3 mph, about a 12% chance of showers ([Covers](https://www.covers.com/nfl/weather-report-week-16-2026)).

**Cardinals at Saints, 1:00 PM (dome) — model ARI +7.5, edge 8.2, against (−6 → −7.5).** The page lists Kedon Slovis, but **Slovis is out (chest/abdomen) and Carson Beck starts**, with Josh Johnson as the backup ([Cardinals.com, Dec 25](https://www.azcardinals.com/news/injury-report-week-16-vs-saints); [Bleacher Report, Dec 21](https://bleacherreport.com/articles/25547612-carson-beck-will-start-cardinals-vs-saints-amid-new-kedon-slovis-injury-update)). That explains the 1.5-point move. For New Orleans, QB Tyler Shough, WR Barion Brown, CB Martin Emerson Jr. and EDGE Anfernee Jennings are out (same Cardinals.com link). I couldn't confirm that Rattler starts, though the page lists him.

**Patriots at Jets, 1:00 PM (outdoors) — model over 41, edge 5.9, flat page / +0.5 at Covers.** **Drake Maye (fibula) is out again.** Tommy DeVito (chest) is questionable but expected to start. RBs TreVeyon Henderson and Reggie Gilliam are out, and Rhamondre Stevenson is questionable ([Ball Exclusives](https://ballexclusives.com/patriots-rule-out-drake-maye-again-tommy-devito-questionable-vs-jets/)). **Jets:** EDGE David Bailey, OL Dylan Parham and TE Jeremy Ruckert are questionable ([NewYorkJets.com, Dec 25](https://www.newyorkjets.com/news/jets-injury-report-week-16-vs-patriots-friday-12-25-2026)). Weather: upper 40s, wind 2–3 mph, dry (Covers).

**No edge:** Browns–Ravens (flagged), Panthers–Steelers (flagged; total edge 3.2), Titans–Raiders (flagged), Jaguars–Cowboys (clean; spread edge 2.7, total 0.1). Monday's Giants–Lions shows DET −6 at a 4.5 edge, but it's flagged (McCarthy 8 of 14).

---

## Data notes

- **I started today's picks run at 8:42 AM ET.** The scheduled 8 AM run hadn't fired. It had also missed by game time on Dec 20 and Dec 25. Without the manual run, SF–KC would have been logged from stale lines, or not at all.
- **The page's starter list is wrong for two games.** It has McCord (MIA) instead of Willis and Slovis (ARI) instead of Beck. Both games are flagged anyway, but the flag is firing for the wrong reason. If a starter changes in a game the model otherwise rates as clean, the page won't catch it. The page lags because nflverse's starter field trails the news.
- **The page's "open" still misses early moves.** Today it hid a 1-point total drop on SF–KC, and on Friday a 3-point move on BUF–DEN. Both logged totals were tagged flat when the market had moved against them.
- **Credits are at 50**, down from 86 Friday morning. Sunday's three `late` runs plus Monday's will use about 8 more. That's fine for this week, but it's worth watching over the last two weeks of the season.
- **Totals still have no market tag** in `picks.json`, and `record` has no "flat" bucket. The buckets above are by hand.
