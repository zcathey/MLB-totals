# Week 16 — Monday, Dec 28

**No play tonight.** Giants at Lions is QB-flagged. J.J. McCarthy has started 8 of the 14 games behind New York's rating, with the rest split between Dart and Winston. The model has DET −10.7, which is a 3.2-point edge on Detroit −7.5. The market has moved toward the model, but a flagged game is never a play. The total has no edge (model 48.6, market 50.5).

Data: today's 8 AM picks run never fired. The newest data was Sunday's 10:21 PM ET `late` run, 19 hours old. I started a picks run at 5:20 PM ET, and it finished in under a minute. Nothing was logged, because the game is flagged. Lines OK (17 events, 8 books on this game). **Odds API credits are down to 18** (see data notes). Written about 5:45 PM ET, before inactives (6:45 PM).

---

## Results since Sunday morning's write-up

| Pick | Market | Line | Close (page / nflverse) | CLV | Result |
|---|---|---|---|---|---|
| 49ers–Chiefs over 47 | flat* | 47 | 47 / 47.5 | 0.0 / +0.5 | **L**, KC 20-9 (29) |

- **The SF–KC over lost by 18 points.** The game finished at 29. The page tags it flat, but Covers had the total down from a 48 open. By the framework it was market-against, and it was called a pass Sunday. The 49ers were missing two top receivers and a starting guard, and they scored 9. The model only sees team-level yards per play, so it couldn't see that. *Bucketed as flat below, to match how the page saw it.
- **The QB-flagged edges from Sunday went 1-2 ATS and 0-1 on totals.** ATL +3.5 lost (TB 26-9, Daniel Jones's first start). MIA +4 won (LAC 22-20). ARI +7.5 lost (NO 41-16, Carson Beck's start). NE–NYJ over 41 lost (NYJ 34-0). Flagged edges are flagged for good reason.

## Running record (logged picks)

| | W-L | CLV (page) | Beat close |
|---|---|---|---|
| Spreads | 15-9 | −0.06 | 2 of 24 |
| Totals | 7-9 | 0.00 | 6 of 16 |
| Agrees | 3-4 (1-4 spreads, 2-0 totals) | — | — |
| Against | 7-8 (4-1 spreads, 3-7 totals) | — | — |
| Flat | 12-6 (10-4 spreads, 2-2 totals) | — | — |

That's 22-18 over 40 graded picks, and none are pending. CLV is still flat at about zero. The spread record is well above its CLV, and that's mostly variance at 24 picks. Totals are 7-9, and that's about where zero CLV should land. The buckets are by hand. `record` has no flat bucket, and totals carry no market tag.

## Backtest (Weeks 4–16, closing lines; Week 16 through Sunday)

| | ATS | O/U |
|---|---|---|
| All edges | 63-49-3 (56%) | 41-41 (50%) |
| Clean (no QB flag) | 32-23-3 (58%) | 25-24 (51%) |
| QB-flagged | 31-26 (54%) | 16-17 (48%) |

Sunday added no clean spread edges. It went 1-2 on flagged ones (MIA W; ATL, ARI L) and 0-3 on totals edges (SF–KC clean; TB–ATL and NE–NYJ flagged). Clean spread edges are still the only line clearly above break-even (52.4%). Totals edges are now exactly 50%.

---

## Giants at Lions, 8:15 PM ET (Ford Field, dome) — QB-flagged, no play

| | Model | Market (page open) | Edge | Move |
|---|---|---|---|---|
| Spread | DET −10.7 | DET −7.5 (−5.5) | 3.2 toward DET | 2 toward DET |
| Total | 48.6 | 50.5 (50) | 1.9 under | 0.5 up |

**Why it's flagged.** nflverse has Dart starting Weeks 1–2 and Jameis Winston Weeks 3–6. McCarthy has started every game since Week 7, so the flag is real this time, not a stale starter list. Dart hurt his knee in Week 2, and ESPN's Dan Graziano isn't counting on him returning this season ([NewsBreak/Gameday NYC, Dec 23](https://www.newsbreak.com/gameday-nyc-397649326/5087933304278-jaxson-dart-return-unlikely-as-giants-prepare-for-lions)). The Giants went 5-3 in McCarthy's starts. Both losses since Week 12 were lopsided, 33-23 to SF and 38-10 at SEA. Even without the flag, I'd want a rating built only on the McCarthy games before trusting a 3.2.

**The line move is smaller than it looks.** The page's open (−5.5, first seen Dec 22) is the low point, not the true open. Detroit opened −6.5 and dropped to −5.5 when Amon-Ra St. Brown hurt his ribs in the Week 15 win over Minnesota ([Bettors Insider, Dec 23](https://bettorsinsider.com/nfl/2026/12/23/lions-giants-line-drops-st-brown-rib-injury/)). It's back up since then. Adam Schefter reported today that St. Brown is "planning to play," though it "could still go either way" ([NBC Sports/Rotoworld, Dec 28](https://www.nbcsports.com/fantasy/football/player-news/2026-12-28/schefty-st-brown-ribs-planning-to-play)). Measured from the real open, the move is about a point (−6.5 to −7/−7.5). That's the St. Brown dip reversing, not new money on Detroit. Books also disagree: Pinnacle is at −7.5, and BetMGM is at −6.5 (−130) as of 5:05 PM ET ([SBD, Dec 28](https://www.sportsbettingdime.com/uncategorized/last-minute-picks-closing-odds-for-giants-vs-lions-dec-28/)).

**Injuries** (final reports):
- **Giants out:** CB Paulson Adebo (shoulder), CB Deonte Banks (concussion), WR Darnell Mooney (knee), G Jon Runyan Jr. (knee). CB Greg Newsome II is on IR after ankle surgery ([ClutchPoints, Dec 28](https://clutchpoints.com/nfl/new-york-giants/giants-injury-report-vs-lions-secondary-rough-shape-monday-night-football)). That's three corners down. Sisi Mauigoa is back at right guard, and Josh Sills moves to left guard for Runyan ([ClutchPoints, Dec 28](https://clutchpoints.com/nfl/new-york-giants/giants-news-new-york-makes-big-change-in-front-j-j-mccarthy-for-mnf-vs-lions)).
- **Lions out:** T Blake Miller (knee), T Giovanni Manu (Achilles), S Thomas Harper (ankle). **Questionable:** WR Amon-Ra St. Brown (ribs), RB Isiah Pacheco (ankle), OL Devin Cochran (knee), DL Tyler Lacy (shoulder), LB Trevor Nowaske (illness). Goff and Aidan Hutchinson aren't on the report ([Detroit Sports Nation, Dec 26](https://detroitsportsnation.com/detroit-lions-injury-report-3-out-5-questionable-giants/ddrysdale/detroit-lions/12/26/2026/518720/)).

The model can't see either side's injuries. A depleted Giants secondary against Goff favors the Lions. Detroit missing two tackles and maybe its top receiver cuts the other way. Neither makes a flagged game playable.

**Total.** There's no edge: the model has 48.6 and the market 50.5. It opened 49.5 and moved up a point (SBD, same link). The page's 50 open came after part of that move. It's a dome, so weather doesn't matter.

**Best numbers** (feed, 5:21 PM ET): DET −7 (−104, BetRivers), NYG +7.5 (−117, Pinnacle). Over 50.5 (−105, FanDuel), under 50.5 (−105, Pinnacle). nflverse has DET −7, 50.5.

---

## Data notes

- **The 8 AM picks run never fired today.** The last scheduled run was Sunday's 10:21 PM ET `late` run. I started a picks run at 5:20 PM ET. That's five missed or badly late morning runs in nine days (Dec 20, 21, 25, 27, 28). Tonight's 6:45 PM `late` run still needs to fire for NYG–DET to get a page close.
- **Odds API credits are at 18.** They were 50 Sunday morning and 32 after last night's run. This page uses about 2 a run, so most of the 14 used since then went to the CBB and MLB pages that share the key. NFL needs about 26 a week, so **unless the quota resets soon, the page runs out of live lines early in Week 17** and falls back to nflverse lines. I don't know the key's reset date. It's worth checking before Thursday.
- **The page's "open" is the first snapshot, not the true open.** For the third straight game day, it missed an early move. This time it caught the low point of a St. Brown dip, so tonight's "2 toward DET" overstates the move. The real move is about 1.
- **Totals still have no market tag** in `picks.json`, and `record` has no "flat" bucket. The buckets above are by hand.
- **Inactives weren't out** when this was written. Watch St. Brown and Pacheco (DET) and Cochran at tackle.
