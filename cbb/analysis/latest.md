# CBB — Thursday, Dec 10, 2026

**No plays today.** It's a 15-game exam-week slate. Torvik has three 3+ point edges, and the line has moved away from the model on all three.

**Best bet:** none today, because the card has no plays (model and market must agree). Best-bet record: **12-10-1** ([ledger](best_bets.md)).

*Every pick is a paper trade until about mid-December, when Torvik's preseason priors wash out. We're close to that point but not past it.*

---

## Yesterday (Dec 9)

**Best bet:** Queens +25.5 at Baylor (BetRivers −107). Final 60-85, Baylor by 25. **W** (and +1 on the BAY −24.5 close).

**Logged picks: 5-6-1, avg CLV −0.17, 4 of 12 beat the close**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| Agrees | 0-1-1 | −0.25 | 1/2 |
| Against | 5-5 | −0.15 | 3/10 |

- Agrees: New Hampshire +32.5 at Marquette lost by 51 (−1.0 CLV). Queens +25 pushed.
- The biggest CLV loss was Arkansas Pine Bluff +44.5 (closed +46.5), and it still covered.
- A third straight day of flat-to-negative CLV.

**Running record (Torvik log)**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 273-239-7 | +0.33 | 37.3% |
| Agrees | 56-53-4 | +0.14 | 27.4% |
| Against | 116-120-2 | +0.26 | 31.4% |
| Flat | 101-66-1 | +0.56 | 52.4% |

At this sample size CLV says more than W-L. The flat-line bucket still carries the CLV. "Agrees" picks, the only bucket we treat as plays, are close to break-even on both measures. Hardwood's log is 299-289-10 overall, +0.15 CLV. When both models had the edge it's 131-105-3, +0.45 CLV.

---

## Today's card

**No plays.** None of today's 3+ point Torvik edges has the market moving toward the model.

---

## Logged but passing (market against)

| Pick | Line / best | Tip (ET) | Model | Move since open |
|---|---|---|---|---|
| Delaware +3 vs William & Mary | +3 Pinnacle −115 | 7:00 PM | DEL −1.3 (edge 4.3) | 4.5 toward W&M |
| Long Beach St. +14.5 at Illinois St. | +14.5 BetOnline −113 | 7:00 PM | ILST −11.1 (edge 3.4) | 1 toward ILST |
| SE Louisiana +20.5 at California | +20.5 BetOnline −110 | 10:00 PM | CAL −16.1 (edge 4.4) | 1 toward CAL |

- **W&M at Delaware.** This is the one to watch. Delaware opened −1.5 and is now a 3-point home dog, a 4.5-point swing in a small game. I found no injury or availability news to explain it. Previews ([Yahoo](https://sports.yahoo.com/mens-college-basketball/articles/delaware-faces-william-mary-looks-092418235.html), [BVM Sports](https://bvmsports.com/2026/12/09/william-mary-faces-delaware-thursday-in-caa-rivalry-rematch/)) list no absences and have Delaware 5-1 at home with four straight home wins. Torvik and Hardwood (DEL −3.7) both like Delaware. An unexplained move this big usually means information we don't have, so this is a pass, not a contrarian spot. True home game at the Bob Carpenter Center.
- **LBSU at Illinois St.** Small drift toward the favorite. No injuries are listed on [ESPN's preview](https://www.espn.com/mens-college-basketball/preview/_/gameId/401924269) or [Covers](https://www.covers.com/sport/basketball/ncaab/teams/main/illinois-state-redbirds/injuries). Hardwood (ILST −7.9) is even further from the market. It's a home game in Normal. Pass.
- **SE Louisiana at Cal.** A 20-point road dog, which has been the model's weak spot. Hardwood (CAL −18.8) is only 1.7 off the market. It's a home game at Haas ([Cal preview](https://calbears.com/news/2026/12/8/mens-basketball-cal-stays-home-for-two-more-tests), no availability notes). Pass.

**Hardwood-only leans (not plays, since picks use Torvik):**
- Lamar −1.5 at Portland (agrees, a 3-point move toward Lamar). Torvik leans Portland, so the models split.
- UMES +34 at Virginia Tech (agrees, 2.5-point move). Torvik's edge is 2.4, under the threshold, and it's a 34-point dog.
- Iowa +1.5 vs Iowa St. (flat). Torvik has no edge.

---

## Notes

- **Data run:** the picks run completed successfully ([run](https://github.com/zcathey/MLB-totals/actions/runs/48584333343)). Lines status ok, 16 events, 362 Odds API credits left.
- **Ratings:** fresh, Torvik CSV updated today at 12:46 UTC.
- **Unmatched team:** "Mt. St. Mary's Mountaineers" (vs Coppin St.). Suggested alias for `ALIASES` in `generate_cbb.py`: `"Mt. St. Mary's Mountaineers": "Mount St. Mary's"`.
- **Neutral sites:** all three logged games are true home games, and ESPN flags none today. No changes to `neutral.json`.
- **Totals:** nothing unusual. The largest gap is Southern Miss at McNeese (Torvik 156.2 vs 150.5, Hardwood 162.6). That's notable but not extreme, and no tempo flag is set.
