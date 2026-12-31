# CBB — Thursday, Dec 31, 2026

**Card (1):** Cornell +32.5 at Gonzaga. *The lines come from ESPN's odds page, as it stood at 8:43 PM ET last night, because the Odds API is still out of credits.*

**Best bet: Cornell +32.5 at Gonzaga (ESPN BET; price not shown), 8:00 PM ET.** Torvik (edge 7.2) and Hardwood (10.2) both pick it, and the line moved a point toward Cornell from the open. But it's a 32.5-point road dog in a stale snapshot, so check the current number first. Best-bet record: **17-19-2** ([ledger](best_bets.md)).

*⚠️ **The Odds API is still down** (`lines.status` "error 401", 0 credits). Today's picks run ([run](https://github.com/zcathey/MLB-totals/actions/runs/52993368819)) succeeded but logged nothing. I projected the card by hand from [ESPN's odds page](https://espn.com/mens-college-basketball/odds). It lists 34 of today's games, with ESPN BET's open and its line as of 8:43 PM ET Dec 30. That's about 14 hours before this write-up, and other books aren't shown. The "move" in this write-up is ESPN BET's open to that snapshot, not our own openers. **None of today's games are in `picks.json`**, so they won't get CLV or grades. Ratings were uploaded 9:13 AM ET yesterday (about 26 hours old now, about 35 hours by the late tips). Every pick is still a paper trade.*

---

## Yesterday (Dec 30)

**Best bet: New Haven +37.5 at Nebraska, L.** Nebraska won 93-53, by 40, so it missed the cover by 2.5. That's another 37+ road dog run over. Best-bet record is now **17-19-2**.

**Logged picks: none.** With no lines, nothing entered the log on Dec 30. The four "market against" passes from yesterday's write-up weren't logged either.

**Late grade from Dec 29:** New Orleans +38 at Kansas finished **93-58**, a Kansas win by 35 ([CBS](https://www.cbssports.com/college-basketball/gametracker/NCAAB_20261229_NORL@KANSAS/)). That's a **cover (W)** on a market-against pass. It's still ungraded in `picks.json`. The reason is in Notes: ESPN now calls the school "LSU New Orleans".

**Running record (Torvik log, unchanged since Dec 29)**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 372-341-12 | +0.26 | 31.5% |
| Agrees | 92-91-7 | +0.12 | 22.6% |
| Against | 155-162-3 | +0.22 | 28.6% |
| Flat | 125-88-2 | +0.44 | 43.7% |

In December, "agrees" is 49-62-7, "against" is 64-72-2 and "flat" is 31-31-1. The bucket we play is below break-even this month. Side logs: Hardwood 429-421-16 (+0.12 CLV), Torvik ×1.2 57-64-4 (+0.00).

---

## Today's card

Torvik has 3 picks among the 34 games: one "agrees" and two "against".

| Pick | Line (ESPN BET) | Tip (ET) | Torvik | Hardwood | Move |
|---|---|---|---|---|---|
| **Cornell +32.5** | +32.5 | 8:00 PM | GONZ −25.3 | −22.3 | −33.5 → −32.5 |

- **Cornell +32.5 (best bet).** Gonzaga is 7-5 and Torvik #16, but all five losses came against good teams (LSU, UCLA, Creighton twice, Michigan St.). Cornell is 8-6 and Torvik #213. It's a campus game at McCarthey Athletic Center, not a neutral site ([Spokesman-Review](https://www.spokesman.com/stories/2026/dec/23/gonzaga-taking-balanced-approach-to-longest-holida/)). Cornell is on the second stop of a Pacific Northwest trip and lost 85-64 at Washington on Monday after missing its first 13 shots ([FingerLakes1](https://www.fingerlakes1.com/2026/12/29/cornell-men-miss-their-first-13-shots-in-85-64-loss-at-washington/)).
- **Injuries:** I found nothing current for either team. The Spokesman's Dec 23 piece mentions only Braden Huff's knee injury, which healed in August. That means none found, not confirmed healthy.
- **Why it's a small play:** the 1-point move is modest, and it's ESPN BET's own number from last night. If the line is back to 33.5 or more this afternoon, the market isn't confirming any more and this becomes a pass. The Torvik ×1.2 shadow model has the edge at only 2.7, so it isn't a pick there. Best bets of 20+ points are 10-10-1 in the ledger, and the last three 20+ road dogs all lost by 35 or more. It's the only play, so it's the best bet by default.

---

## Logged but passing

These aren't actually in the log, because there was no data run with lines.

**Market against (2):**

| Pick | Edge (Torvik / HW) | Move | Tip (ET) |
|---|---|---|---|
| Marquette +1.5 at Creighton | 3.5 / 6.1 | MARQ −1.5 → CREI −1.5 | 5:00 PM |
| UL Monroe +15.5 at Old Dominion | 3.4 / 1.4 | −14.5 → −15.5 | 2:00 PM |

- **Marquette:** both models pick it, but the line has swung 3 points or more toward Creighton. [Sportbusy](https://www.sportbusy.com/games/ncaam/14526498-marquette-golden-eagles-at-creighton-bluejays-2026-12-31/) has Marquette opening −2 and Creighton now −2.5, a 4.5-point swing. A possible reason: Marquette guard Nigel James Jr. hurt his hand in practice on Dec 21, and Marquette's Dec 28 release doesn't say whether he's back ([Marquette release](https://urbanmilwaukee.com/pressrelease/mubb-travels-to-creighton-for-new-years-eve-matchup/)). A move that size with possible injury news is exactly what the pass rule is for.
- **Near miss (both models, line moving their way):** James Madison −3.5 vs Arkansas St. (Torvik 2.4, HW 2.9; the line moved from −2.5).
- **Hardwood-only "agrees":** UC Santa Barbara −8.5 at Cal Baptist (HW 5.0, Torvik 1.0; the line moved from −7.5).
- **Tempo flags:** none on these 34 games.

---

## Notes

- **The Odds API key is still out of credits (HTTP 401, 0 remaining), for the second straight day.** Until the `ODDS_API_KEY` secret is topped up, there are no lines, picks, openers, closers or CLV. A manual `mode=picks` dispatch before tonight's tips would still log today's slate.
- **Suggested alias:** ESPN now lists New Orleans as **"LSU New Orleans"**. It's in `games.json` → `unmatched` with 19 games. As a result, Hardwood has no rating for New Orleans, and the Dec 29 Kansas pick can't grade from ESPN. Suggested fix: add `'lsu new orleans': 'New Orleans'` to `ALIASES` in `generate_cbb.py`. The other unmatched ESPN names are non-D1 schools.
- **Duplicate picks run again:** a second `picks` run started at 10:47 AM ET ([run 52993484551](https://github.com/zcathey/MLB-totals/actions/runs/52993484551)), 47 seconds after this task's run. It cost nothing today, but once the key has credits it will burn a few extra every day. Another scheduled task is still dispatching at 10:45.
- **Unmatched teams (today's lines):** none. All 68 teams matched Torvik names.
- **Neutral sites:** none. Every game on the list is on campus, including Gonzaga (McCarthey) and Creighton (CHI Health Center). No changes to `neutral.json`.
- **Coverage gap:** ESPN's page doesn't list every game today. Sportsbook Review shows Eastern Kentucky at West Florida (5 PM ET), and ESPN's list doesn't have it. Games missing from the list weren't projected.
- **Totals (tracking only):** nothing unusually large where the models agree. The biggest gaps (Troy-App St. under by Torvik, CSUN-Sacramento St. under by Hardwood) are each one model only, with the other near the market.
